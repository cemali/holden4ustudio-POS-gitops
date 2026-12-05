# holden4ustudio-POS-gitops

GitOps repo for the POS server. **Argo CD watches this repo** and makes the
cluster match it. The app code lives in `holden4ustudio-POS`; its CI pipeline
builds an image and writes the new tag into `apps/pos-server/kustomization.yaml`.

```
push to holden4ustudio-POS (main)
  -> CI: test + audit -> build & push image ghcr.io/<user>/holden4ustudio-pos:sha-xxxxxxx
  -> CI: commit new tag to this repo
  -> Argo CD notices (every ~3 min) -> rolls out the new pod
```

## Layout

| Path | What it is |
|---|---|
| `apps/pos-server/namespace.yaml` | `pos` namespace |
| `apps/pos-server/pvc.yaml` | 1Gi disk for the NeDB files (`/app/databases`) |
| `apps/pos-server/deployment.yaml` | 1 pod, `Recreate` strategy, non-root, health probes |
| `apps/pos-server/service.yaml` | Public `LoadBalancer` on port 80 -> container 8001 |
| `apps/pos-server/kustomization.yaml` | Ties it together; **`newTag` = version that runs** |
| `argocd/pos-server-app.yaml` | Argo CD Application pointing at `apps/pos-server` |

> Why only 1 replica: NeDB stores data in files on a single disk, so two pods
> would corrupt it. To scale out later, move to a real database (e.g. MongoDB).

## One-time setup

### 1. Put your GitHub username in the files
```bash
grep -rl GITHUB_USERNAME . | xargs sed -i 's/GITHUB_USERNAME/<your-github-username-lowercase>/g'
```
(GHCR image names must be lowercase.)

### 2. Install Argo CD on the cluster
```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd            # wait until all are Running
```

Open the UI:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# browse to https://localhost:8080  (accept the self-signed cert warning)
```
Username `admin`; password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```
Change the password after first login, then delete `argocd-initial-admin-secret`.

### 3. Let the cluster pull your private image
Create a GitHub **personal access token (classic)** with only `read:packages`, then:
```bash
kubectl create namespace pos
kubectl -n pos create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<your-github-username> \
  --docker-password=<read-packages-token>
```
(If you make the GHCR package public instead, you can skip this.)

### 4. If this GitOps repo is private, give Argo CD read access
```bash
kubectl -n argocd create secret generic gitops-repo \
  --from-literal=type=git \
  --from-literal=url=https://github.com/<your-github-username>/holden4ustudio-POS-gitops.git \
  --from-literal=username=<your-github-username> \
  --from-literal=password=<token-with-read-access-to-this-repo>
kubectl -n argocd label secret gitops-repo argocd.argoproj.io/secret-type=repository
```

### 5. Create the Application
```bash
kubectl apply -n argocd -f argocd/pos-server-app.yaml
```

### 6. Let CI write to this repo
In the **app** repo (`holden4ustudio-POS`) -> Settings -> Secrets and variables -> Actions,
add a secret **`GITOPS_TOKEN`**: a fine-grained token with **Contents: Read and write**
on `holden4ustudio-POS-gitops` only.

## Check it's running
```bash
kubectl -n pos get pods,svc,pvc
kubectl -n pos get svc pos-server -o jsonpath='{.status.loadBalancer.ingress[0]}'; echo
curl http://<EXTERNAL-IP>/           # -> Real time POS web app running.
```

## Roll back
Revert the tag commit in this repo (`git revert <commit>` and push). Argo CD
deploys the previous image. Don't edit the cluster by hand: `selfHeal` undoes it.
