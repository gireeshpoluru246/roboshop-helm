# RoboShop Helm Charts

This repo deploys RoboShop components to an EKS cluster using **Helm charts**.

| Chart | What it deploys | README |
|---|---|---|
| `mongodb` | MongoDB database (StatefulSet + EBS volume) | [mongodb/README.md](mongodb/README.md) |
| `catalogue` | Catalogue backend service (Deployment + HPA) | [catalogue/README.md](catalogue/README.md) |

---

## What is Helm?

Helm is a tool for Kubernetes that does two jobs:

1. **Package manager for Kubernetes.** Just like `dnf` installs software on Linux, Helm installs ready-made applications (open-source tools like the EBS CSI driver, Prometheus, Nginx ingress) into a Kubernetes cluster with one command.
2. **Templating for manifest files.** For our own applications, Helm lets us write manifest files once with placeholders, and fill in the values per environment. This way the same chart works for dev, uat and prod.

### Why do we need it?

Without Helm, every environment needs its own copy of every manifest file. If prod needs 5 replicas and dev needs 1, you end up maintaining two nearly identical YAML files. Change one, forget the other, and environments drift apart.

With Helm:

- Manifests are written **once** as templates.
- Only the **values** change between environments.
- Every install/upgrade is recorded as a **revision**, so you can see history and roll back.

### The Docker comparison

Think of it in two steps, the same way as Docker:

| Docker | Helm |
|---|---|
| Build the image (`Dockerfile`) | Build the chart (templates + values) |
| Run the image (`docker run`) | Install the chart (`helm install`) |

---

## Helm vs Terraform: same idea

If you know Terraform, Helm will feel familiar.

| Terraform | Helm | Purpose |
|---|---|---|
| `main.tf` / resources | `templates/*.yaml` | The actual resource definitions with placeholders |
| `variables.tf` (defaults) | `values.yaml` | Default values for the placeholders |
| `terraform.tfvars` | `values-dev.yaml`, `values-prod.yaml` | Environment-specific values that override defaults |
| `-var="key=value"` | `--set key=value` | Override one value from the command line |

---

## Chart structure

```
catalogue/
├── Chart.yaml          # chart name, version, description
├── values.yaml         # default values
├── values-dev.yaml     # dev overrides
├── values-prod.yaml    # prod overrides
└── templates/          # manifest files with placeholders
    ├── deployment.yaml
    ├── service.yaml
    └── statefulset.yaml
```

In this repo, each chart keeps all its manifests in one file, `templates/manifest.yaml`, separated by `---`. Helm reads every file inside `templates/`, so one file or many files both work.

### Chart.yaml

Tells Helm what the chart is.

```yaml
apiVersion: v2          # Helm 3 chart format
name: catalogue         # chart name
version: 0.1.0          # version of the chart itself
description: roboshop catalogue
appVersion: 1.0.0       # version of the application inside the chart
```

`version` and `appVersion` are different things:

- `version` changes when you change the **chart** (templates, values).
- `appVersion` is the version of the **application** you are deploying.

### Templates and values

A template uses `{{ .Values.<path> }}` to read from the values file.

```yaml
# templates/manifest.yaml
spec:
  replicas: {{ .Values.deployment.replicas }}
```

```yaml
# values.yaml
deployment:
  replicas: 2
```

When Helm renders this, the manifest becomes `replicas: 2`.

To see the final YAML without installing anything:

```bash
helm template catalogue . -f values-dev.yaml
```

---

## Semantic versioning

Charts and applications follow **semantic versioning**: `x.y.z`

| Part | Name | When to increase | Example |
|---|---|---|---|
| `x` | Major | Big changes that can break existing users | `3.22.2` → `4.0.0` |
| `y` | Minor | New features, still backward compatible | `3.21.0` → `3.22.0` |
| `z` | Patch | Bug fixes only | `3.22.0` → `3.22.1` → `3.22.2` |

When the major or minor number goes up, the numbers to its right reset to `0`.

---

## Helm commands

| Command | What it does |
|---|---|
| `helm install <release> .` | Install a chart for the first time |
| `helm upgrade <release> .` | Apply changes to an already installed chart |
| `helm upgrade --install <release> .` | Install if not present, upgrade if present. **Use this one in scripts and pipelines.** |
| `helm list -n <namespace>` | List all installed releases |
| `helm history <release> -n <namespace>` | Show every revision of a release |
| `helm rollback <release> <revision> -n <namespace>` | Go back to an older revision |
| `helm uninstall <release> -n <namespace>` | Remove a release and its resources |
| `helm template <release> .` | Print the rendered YAML without installing |

The `.` means "the chart is in the current folder". `<release>` is the name you give this installation.

Our templates already set `namespace: roboshop` inside the manifests, so the resources land in `roboshop` either way. Passing `-n roboshop` as well keeps the Helm release record in the same namespace, so `helm list -n roboshop` shows it.

### Values priority

When the same value is set in more than one place, the last one wins:

```
values.yaml  <  -f values-dev.yaml  <  --set key=value
(lowest)                                 (highest)
```

So `values.yaml` holds the defaults, the environment file overrides some of them, and `--set` overrides anything for that one command.

---

## Deploying to different environments

The same chart is deployed to dev, uat and prod. Only two things change: **which cluster** and **which values file**.

```bash
env=dev    # dev | uat | prod

# 1. point kubectl to the right cluster
aws eks update-kubeconfig --region us-east-1 --name roboshop-$env

# 2. install/upgrade with that environment's values
helm upgrade --install catalogue . -f values-$env.yaml -n roboshop
```

### Releasing a new application version

Every `docker build` produces a new image version. To roll it out, you don't edit any file. Just override the image version with `--set`:

```bash
helm upgrade --install catalogue . \
  -f values-prod.yaml \
  --set deployment.imageVersion=1.0.1 \
  -n roboshop
```

This is exactly what a CI/CD pipeline does after building a new image.

If the new version is bad:

```bash
helm history catalogue -n roboshop
helm rollback catalogue <previous-revision> -n roboshop
```

---

## Installing an open-source chart: AWS EBS CSI driver

MongoDB needs a disk that survives pod restarts. On EKS, that disk is an **EBS volume**, and Kubernetes needs the **EBS CSI driver** to create and attach EBS volumes. This is a good example of Helm as a package manager.

**Step 1: Give the worker nodes permission.** Attach the AWS managed policy `AmazonEBSCSIDriverPolicy` to the IAM role used by the EKS worker nodes. Without it, the driver runs but cannot create volumes.

**Step 2: Install the driver using Helm.**

```bash
helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm repo update

helm upgrade --install aws-ebs-csi-driver \
    --namespace kube-system \
    aws-ebs-csi-driver/aws-ebs-csi-driver
```

- `helm repo add` registers a chart repository, like adding a yum repo.
- `helm repo update` downloads the latest list of charts from it.
- `aws-ebs-csi-driver/aws-ebs-csi-driver` means `<repo-name>/<chart-name>`.

Check it is running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
```

---

## Files at the root of this repo

These are cluster-level resources applied once with `kubectl`, before installing the charts.

| File | What it creates |
|---|---|
| [01-namespace.yaml](01-namespace.yaml) | `roboshop` namespace where all components run |
| [02-ebs-sc.yaml](02-ebs-sc.yaml) | `roboshop-ebs` StorageClass that creates EBS volumes using the CSI driver |

About the StorageClass:

- `provisioner: ebs.csi.aws.com` means volumes are created by the EBS CSI driver.
- `reclaimPolicy: Retain` keeps the EBS volume even after the PVC is deleted, so database data is not lost by mistake.
- `volumeBindingMode: WaitForFirstConsumer` waits until a pod is scheduled before creating the volume, so the volume is created in the same Availability Zone as the node. An EBS volume can only attach to a node in its own AZ.

---

## Full setup order

```bash
# 0. connect to the cluster
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev

# 1. namespace
kubectl apply -f 01-namespace.yaml

# 2. EBS CSI driver (after attaching AmazonEBSCSIDriverPolicy to the node IAM role)
helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm repo update
helm upgrade --install aws-ebs-csi-driver --namespace kube-system aws-ebs-csi-driver/aws-ebs-csi-driver

# 3. storage class
kubectl apply -f 02-ebs-sc.yaml

# 4. database first
cd mongodb
helm upgrade --install mongodb . -n roboshop
cd ..

# 5. then the backend that depends on it
cd catalogue
helm upgrade --install catalogue . -f values-dev.yaml -n roboshop
cd ..

# 6. verify
helm list -n roboshop
kubectl get pods,svc,pvc,hpa -n roboshop
```

MongoDB goes first because catalogue connects to it on startup.

---

## Key takeaways

- Helm is the **package manager** for Kubernetes and a **templating tool** for our own manifests.
- A chart = `Chart.yaml` + `values.yaml` + `templates/`.
- Write manifests once, change only the values per environment.
- `values.yaml` < `-f values-<env>.yaml` < `--set`. Last one wins.
- Use `helm upgrade --install` so the same command works the first time and every time after.
- New image version? `--set deployment.imageVersion=<new>`, no file edits needed.
- Every upgrade is a revision. `helm history` and `helm rollback` save you when a release goes wrong.
- Versions follow `major.minor.patch`.