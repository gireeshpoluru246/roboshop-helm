# MongoDB Chart

Deploys the RoboShop **MongoDB** database into the `roboshop` namespace.

MongoDB stores data, so it needs a **stable identity** and a **disk that survives restarts**. That is why it runs as a **StatefulSet** with an EBS volume, not as a Deployment.

---

## What this chart creates

| Resource | Name | Purpose |
|---|---|---|
| Service (headless) | `mongodb-headless` | Gives each pod its own stable DNS name |
| StatefulSet | `mongodb` | Runs the MongoDB pods with a fixed identity |
| PersistentVolumeClaim | `mongodb-data-mongodb-0` | One EBS disk per pod, created from `volumeClaimTemplates` |
| Service (normal) | `mongodb` | Single address other components use to reach MongoDB |

```
catalogue pod
     │
     ▼
 mongodb (Service, port 27017)
     │
     ▼
 mongodb-0 (Pod)  ──►  mongodb-data-mongodb-0 (PVC)  ──►  EBS volume
     ▲
 mongodb-headless (Service, clusterIP: None)
```

---

## Files

```
mongodb/
├── Chart.yaml
├── values.yaml
└── templates/
    └── manifest.yaml
```

### Chart.yaml

```yaml
apiVersion: v2
name: mongodb
version: 0.1.0        # chart version
description: roboshop mongodb database
appVersion: 1.0.0     # MongoDB image version this chart is built for
```

### values.yaml

```yaml
statefulset:
  replicas: 1
  imageURL: joindevops/mongodb
  imageVersion: 1.0.0
  storage: "1Gi"
  storageClassName: "roboshop-ebs"
```

| Value | Used in | Meaning |
|---|---|---|
| `statefulset.replicas` | `spec.replicas` | Number of MongoDB pods |
| `statefulset.imageURL` | container `image` | Image repository |
| `statefulset.imageVersion` | container `image` | Image tag |
| `statefulset.storage` | `volumeClaimTemplates` | Size of each EBS volume |
| `statefulset.storageClassName` | `volumeClaimTemplates` | StorageClass that creates the volume |

The image line in the template joins two values:

```yaml
image: "{{ .Values.statefulset.imageURL }}:{{ .Values.statefulset.imageVersion }}"
# renders to: joindevops/mongodb:1.0.0
```

---

## Key concepts in this chart

### Why a StatefulSet?

| Deployment | StatefulSet |
|---|---|
| Pod names are random (`catalogue-7d9f8-xk2p`) | Pod names are fixed (`mongodb-0`, `mongodb-1`) |
| All pods can share one volume or none | Each pod gets **its own** volume |
| Good for stateless apps (backend, frontend) | Good for databases and anything storing data |
| Pod is replaced with a new identity | Pod comes back with the **same name and same disk** |

### Headless service

```yaml
spec:
  clusterIP: None
```

A headless service has no single cluster IP. Instead, it gives each pod a DNS name of its own:

```
mongodb-0.mongodb-headless.roboshop.svc.cluster.local
```

A StatefulSet requires one, linked through `serviceName: "mongodb-headless"`.

The second, normal `mongodb` service is what applications use. Catalogue connects to `mongodb://mongodb:27017/catalogue`.

### volumeClaimTemplates

Instead of creating a PVC by hand, the StatefulSet creates one PVC **per pod** from this template. The PVC asks the `roboshop-ebs` StorageClass for a 1Gi disk, and the EBS CSI driver creates the EBS volume in AWS.

The volume is mounted at `/data/db`, which is where MongoDB keeps its data files.

---

## Prerequisites

Do these once per cluster (see the [root README](../README.md)):

1. `roboshop` namespace: `kubectl apply -f ../01-namespace.yaml`
2. `AmazonEBSCSIDriverPolicy` attached to the worker node IAM role
3. EBS CSI driver installed with Helm
4. `roboshop-ebs` StorageClass: `kubectl apply -f ../02-ebs-sc.yaml`

---

## Install / upgrade

From inside the `mongodb/` folder:

```bash
helm upgrade --install mongodb . -n roboshop
```

Change one value without editing files:

```bash
helm upgrade --install mongodb . -n roboshop --set statefulset.imageVersion=1.0.1
```

This chart has no `values-dev.yaml` / `values-prod.yaml` yet. If prod needs a bigger disk, add a `values-prod.yaml`:

```yaml
statefulset:
  storage: "10Gi"
```

and install with `-f values-prod.yaml`.

---

## Verify

```bash
helm list -n roboshop
kubectl get statefulset,pods,svc -n roboshop -l component=mongodb
kubectl get pvc -n roboshop
```

The PVC status should be `Bound`. If it stays `Pending`, check that the EBS CSI driver is running and that the node IAM role has the EBS policy.

---

## Uninstall

```bash
helm uninstall mongodb -n roboshop
```

The PVC is **not** deleted by `helm uninstall`, and because the StorageClass uses `reclaimPolicy: Retain`, the EBS volume stays in AWS even if the PVC is deleted later. This protects data, but remember to clean up the volume in the AWS console when you no longer need it, or it keeps costing money.