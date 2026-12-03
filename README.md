# DSO202 Practical 4 - GitOps with Argo CD

My DSO202 Practical 4: deploying a web app to a kind cluster with Argo CD, using this repo as the source of truth.

## What's in this repo

- `manifests/` - Kubernetes manifests that Argo CD watches and syncs to the `demo-app` namespace
- `evidence/` - numbered screenshots of each step
- `argocd-app.yaml` - the Argo CD Application (`my-webapp`) with automated sync, prune and self-heal
- [Practical-04-Report.md](Practical-04-Report.md) - the full report

## Reproduce

With Argo CD installed in the `argocd` namespace:

```bash
kubectl apply -f argocd-app.yaml
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
