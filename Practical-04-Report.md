# DSO202 - Practical 4 Report
## GitOps with Argo CD

**Student ID:** 02230302
**Date:** 03/12/2026

---

## 1. Aim

The aim of this practical is to use Argo CD to deploy an app to Kubernetes the GitOps way. The Git repository is the single source of truth, and Argo CD keeps the cluster matching what is in Git. Three experiments test scaling through Git, self-healing after a manual change, and pruning a deleted resource.

## 2. Setup

| Item | Value |
|---|---|
| Machine | MacBook Air, Apple Silicon (M4), arm64 |
| Docker Desktop | 29.7.2 |
| kind | v0.33.0 |
| kubectl (client) | v1.37.1 |
| Cluster | existing kind cluster `dso202` (1 control plane, 2 workers), Kubernetes v1.37.0 |
| Argo CD | v3.6.4 (official stable manifest) |
| Git repo | https://github.com/tandinomu/dso202-practical-04.git |
| App image | nginxdemos/hello:plain-text |

The internet connection was very slow, so the Argo CD, redis, dex and nginxdemos/hello images were pulled once on the Mac with `docker pull` and loaded into the nodes with `kind load docker-image ... --name dso202`. The Argo CD pull policy was changed to `IfNotPresent` so the pods used the loaded images instead of downloading them again.

## 3. Procedure and Observations

### Step 1 - Check the cluster

![Nodes](evidence/01-nodes.png)

All three nodes of the `dso202` cluster were `Ready`.

### Step 2 - Install Argo CD

![Argo CD install](evidence/02-argocd-install.png)

The normal `kubectl apply` failed on the ApplicationSet CRD because its annotation was too long, so the manifest was applied again with `--server-side --force-conflicts`, which worked.

![Argo CD pods](evidence/03-argocd-pods.png)

All seven Argo CD pods were `Running` and `Ready` in the `argocd` namespace.

### Step 3 - Admin password and login page

![Password hidden](evidence/04-admin-password.png)

The initial admin password was read from the `argocd-initial-admin-secret` secret. It is hidden here and was not saved anywhere.

![Login page](evidence/05-ui-login.png)

`kubectl port-forward svc/argocd-server -n argocd 8080:443` was started, and the Argo CD login page opened at https://localhost:8080.

### Step 4 - Create and push the manifests

![Initial commit](evidence/06-initial-commit.png)

`manifests/deployment.yaml` (2 replicas of `nginxdemos/hello:plain-text`) and `manifests/service.yaml` (ClusterIP on port 80) were created, committed as "Initial deployment with 2 replicas" and pushed to `main`.

### Step 5 - Create the Argo CD Application

![Apply app](evidence/07-apply-app.png)

`argocd-app.yaml` creates the `my-webapp` Application. It watches the `manifests` folder on `HEAD` and deploys to the `demo-app` namespace, with automated sync, `prune`, `selfHeal` and `CreateNamespace=true`.

![Demo pods](evidence/08-demo-pods.png)

Argo CD created the namespace and deployed 2 pods, and the app showed `Synced` and `Healthy`.

![App tree](evidence/09-ui-app-tree.png)

The UI tree shows the app, the service, the deployment, the replica set and the 2 pods, all healthy.

### Step 6 - Experiment 1: Scale through Git

![Commit 4 replicas](evidence/10-exp1-commit.png)

`replicas` was changed from 2 to 4 in Git, then committed and pushed.

![UI 4 pods](evidence/11-exp1-ui-4-pods.png)

![4 pods](evidence/12-exp1-pods.png)

After a refresh, Argo CD synced to the new commit and 4 pods were running. Nothing was run with kubectl to scale the app.

### Step 7 - Experiment 2: Self-heal after a manual change

![Scale to 1](evidence/13-exp2-scale-to-1.png)

The deployment was scaled to 1 by hand with `kubectl scale`, and three pods started terminating straight away.

![UI self heal](evidence/14-exp2-ui-self-heal.png)

![Back to 4](evidence/15-exp2-pods-after.png)

About 15 seconds later Argo CD had noticed the drift and put it back to 4 pods, because Git still says 4.

### Step 8 - Experiment 3: Delete a resource through Git

![Delete service](evidence/16-exp3-delete-service.png)

`manifests/service.yaml` was deleted from the repo, committed and pushed.

![UI service pruned](evidence/17-exp3-ui-service-pruned.png)

![Service gone](evidence/18-exp3-svc-gone.png)

Because `prune: true` is set, Argo CD deleted `webapp-svc` from the cluster. The UI tree no longer shows the service, and `kubectl get svc -n demo-app` returns nothing.

## 4. Conclusion

In this practical Argo CD was installed on the kind cluster and connected to a GitHub repository. Every change to the app was made by pushing to Git, and Argo CD applied it to the cluster on its own. The experiments showed that scaling through Git works, that manual changes are undone by self-heal, and that files deleted from Git are removed from the cluster by prune. This shows how GitOps keeps the cluster in the same state as Git and makes every change easy to track.

Commands and screenshots were produced with help from Claude Code.
