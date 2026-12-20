# Catalogue Chart

Deploys the RoboShop **catalogue** backend service into the `roboshop` namespace.

Catalogue is a stateless backend. It reads product data from MongoDB and exposes it on port `8080`. Because it stores nothing locally, it runs as a **Deployment** and scales up and down automatically with an **HPA**.

---

## What this chart creates

| Resource | Name | Purpose |
|---|---|---|
| ConfigMap | `catalogue` | Holds `MONGO_URL`, passed to the container as an environment variable |
| Deployment | `catalogue` | Runs the catalogue pods with health checks and resource limits |
| Service | `catalogue` | Stable address for other components, port `8080` |
| HorizontalPodAutoscaler | `catalogue` | Adds or removes pods based on CPU usage |

```
other services (e.g. frontend)
          │
          ▼
  catalogue (Service, port 8080)
          │
   ┌──────┴──────┐
   ▼             ▼
catalogue pod  catalogue pod   ◄── HPA scales 1..10 pods
   │   (env from ConfigMap: MONGO_URL)
   ▼
mongodb (Service, port 27017)
```

---

## Files

```
catalogue/
├── Chart.yaml
├── values.yaml         # defaults
├── values-dev.yaml     # dev overrides
├── values-prod.yaml    # prod overrides
└── templates/
    └── manifest.yaml
```

### Chart.yaml

```yaml
apiVersion: v2
name: catalogue
version: 0.1.0        # chart version
description: roboshop catalogue
appVersion: 1.0.0     # catalogue app version
```

### values.yaml

```yaml
configmap:
  mongoUrl: mongodb://mongodb:27017/catalogue
deployment:
  replicas: 2
  imageURL: joindevops/catalogue
  imageVersion: 1.0.0
  resources:
    requests:
      cpu: "50m"
      memory: "128Mi"
    limits:
      cpu: "75m"
      memory: "128Mi"
hpa:
  minReplicas: "1"
  maxReplicas: "10"
  avgCPU: "80"
```

| Value | Used in | Meaning |
|---|---|---|
| `configmap.mongoUrl` | ConfigMap `MONGO_URL` | Where catalogue finds MongoDB |
| `deployment.replicas` | Deployment `spec.replicas` | Starting number of pods |
| `deployment.imageURL` | container `image` | Image repository |
| `deployment.imageVersion` | container `image` | Image tag. Override this on every release |
| `deployment.resources.requests.*` | container `resources` | CPU/memory reserved for each pod |
| `deployment.resources.limits.*` | container `resources` | Maximum CPU/memory a pod can use |
| `hpa.minReplicas` | HPA | Never go below this many pods |
| `hpa.maxReplicas` | HPA | Never go above this many pods |
| `hpa.avgCPU` | HPA | Target average CPU % (of the request) across pods |

### values-dev.yaml and values-prod.yaml

Both files currently override only `configmap.mongoUrl`. Everything else comes from `values.yaml`.

As environments start to differ, put only the **differences** in these files. For example, prod could run more pods with more CPU:

```yaml
# values-prod.yaml
configmap:
  mongoUrl: mongodb://mongodb:27017/catalogue
deployment:
  replicas: 3
  resources:
    limits:
      cpu: "200m"
hpa:
  minReplicas: "3"
```

Helm merges the files, so any key you leave out keeps its value from `values.yaml`.

---

## Key concepts in this chart

### ConfigMap as environment variables

```yaml
envFrom:
- configMapRef:
    name: catalogue
```

Every key in the ConfigMap becomes an environment variable inside the container. So the app sees `MONGO_URL=mongodb://mongodb:27017/catalogue`. Changing the database address means changing a value, not rebuilding the image.

`mongodb` in that URL is the name of the MongoDB **Service** from the [mongodb chart](../mongodb/README.md). Kubernetes DNS resolves it to the database pods.

### Health checks (probes)

All three probes call `GET /health` on port `8080`.

| Probe | Question it answers | Settings here | What happens on failure |
|---|---|---|---|
| `startupProbe` | Has the app finished starting? | 30 tries × 10s = up to **5 minutes** | Pod is restarted |
| `livenessProbe` | Is the app still alive? | Checks every 10s, 1 failure is enough | Pod is restarted |
| `readinessProbe` | Is the app ready to take traffic? | Starts after 5s, checks every 10s | Pod is removed from the Service endpoints (no restart) |

Liveness and readiness only begin after the startup probe succeeds. This stops Kubernetes from killing a slow-starting app too early.

### Resources: requests and limits

- **Requests** are what the scheduler reserves for the pod. The pod is placed only on a node that has this much free.
- **Limits** are the ceiling. A container using more CPU than its limit is slowed down. A container using more memory than its limit is killed (`OOMKilled`).
- `50m` = 50 millicores = 0.05 of one CPU core. `128Mi` = 128 mebibytes.

### Horizontal Pod Autoscaler

The HPA watches average CPU across catalogue pods. If it goes above **80% of the CPU request**, it adds pods (up to 10). When load drops, it removes pods (down to 1).

The HPA needs **metrics-server** running in the cluster to read CPU usage. Without it, `kubectl get hpa` shows `<unknown>` for targets.

Once the HPA is active, it controls the replica count. `deployment.replicas` only sets the starting count.

### Labels and selectors

The Deployment, its pods and the Service all use the same labels:

```yaml
project: roboshop
component: catalogue
tier: backend
```

The Deployment uses them to know which pods it owns. The Service uses them to know which pods to send traffic to. If the labels don't match, the Service has no endpoints and traffic goes nowhere.

---

## Prerequisites

1. `roboshop` namespace exists (`kubectl apply -f ../01-namespace.yaml`)
2. [mongodb chart](../mongodb/README.md) is installed and running
3. metrics-server is installed (for the HPA)

---

## Install / upgrade

From inside the `catalogue/` folder:

```bash
env=dev   # dev | prod
aws eks update-kubeconfig --region us-east-1 --name roboshop-$env

helm upgrade --install catalogue . -f values-$env.yaml -n roboshop
```

### Release a new image version

After CI builds a new image (for example `joindevops/catalogue:1.0.1`):

```bash
helm upgrade --install catalogue . \
  -f values-prod.yaml \
  --set deployment.imageVersion=1.0.1 \
  -n roboshop
```

`--set` has the highest priority, so it overrides the `imageVersion` from both values files.

### Preview before applying

```bash
helm template catalogue . -f values-dev.yaml
```

---

## Verify

```bash
helm list -n roboshop
helm history catalogue -n roboshop
kubectl get deploy,pods -n roboshop -l component=catalogue
kubectl get cm,svc,hpa catalogue -n roboshop
```

Check the app sees the right database:

```bash
kubectl exec -n roboshop deploy/catalogue -- env | grep MONGO_URL
```

---

## Roll back

```bash
helm history catalogue -n roboshop
helm rollback catalogue <revision> -n roboshop
```

---

## Uninstall

```bash
helm uninstall catalogue -n roboshop
```