# RabbitMQ GitOps

**GitOps deployment of a RabbitMQ cluster on Kubernetes with Argo CD. The cluster's desired state lives in this repo, and Argo CD keeps it in sync automatically.**

An Argo CD `Application` installs the **Bitnami RabbitMQ Helm chart** (14.x) into the `rabbitmq` namespace and takes its Helm values from `values.yaml` in this repository. Any change pushed to `main` is applied to the cluster. Drift is self-healed, and removed resources are pruned.

---

## Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|git push values.yaml| GH[(GitHub<br/>rabbitmq-gitops)]
    subgraph K8s["Kubernetes cluster"]
        ACD[Argo CD<br/>namespace: argocd<br/>Application: rabbitmq-cluster]
        subgraph NS["namespace: rabbitmq"]
            RMQ[RabbitMQ StatefulSet<br/>replicaCount: 1]
            SVC[Services · Secrets · PVC]
        end
    end
    ACD -->|watch values.yaml| GH
    ACD -->|pull chart rabbitmq 14.x.x| BN[(Bitnami Helm repo)]
    ACD -->|helm template + apply<br/>automated sync · prune · selfHeal ·<br/>CreateNamespace| NS
```

| File | Purpose |
|---|---|
| `rabbitmq-app.yaml` | Argo CD `Application`: chart source, values file URL, destination namespace, and sync policy |
| `values.yaml` | Helm overrides: admin credentials and replica count |

## Deploy

Prerequisites are a Kubernetes cluster (kind, minikube or a managed cluster) with Argo CD installed.

```bash
kubectl apply -n argocd -f rabbitmq-app.yaml
kubectl -n argocd get applications            # wait for Synced / Healthy
kubectl -n rabbitmq get pods
kubectl -n rabbitmq port-forward svc/rabbitmq-cluster 15672:15672   # management UI
```

To scale or reconfigure, edit `values.yaml` (for example `replicaCount: 3`), commit and push. Argo CD rolls out the change.

> ⚠️ `values.yaml` currently holds a plain-text demo password. For anything beyond local testing, keep credentials in a Kubernetes Secret (`auth.existingPasswordSecret`) or use Sealed Secrets or External Secrets instead of committing them.

## Tech stack

Kubernetes · Argo CD · Helm · Bitnami RabbitMQ chart · GitOps
