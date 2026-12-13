# holden4ustudio-POS-gitops

GitOps repository for the holden4ustudio POS. **Argo CD** watches this repo and
keeps the cluster matching it. CI in the app repo
(`cemali/holden4ustudio-POS`) updates the image tag here on every push to `main`.

## Layout
| Path | What |
|---|---|
| `apps/pos-server/namespace.yaml` | Namespace `pos` |
| `apps/pos-server/pvc.yaml` | 1Gi volume for the NeDB database files |
| `apps/pos-server/deployment.yaml` | The POS server (`ghcr.io/cemali/holden4ustudio-pos`, public image) |
| `apps/pos-server/service.yaml` | Private `ClusterIP` Service (container-native LB + IAP BackendConfig annotations) |
| `apps/pos-server/ingress.yaml` | GKE HTTPS load balancer on static IP `pos-ip` |
| `apps/pos-server/managed-cert.yaml` | Google-managed certificate for `pos.holden4ustudiocloud.com` |
| `apps/pos-server/frontend-config.yaml` | HTTP → HTTPS redirect |
| `apps/pos-server/backend-config.yaml` | IAP (Google sign-in), health check, HSTS header |
| `apps/pos-server/kustomization.yaml` | Lists the files above; CI bumps `newTag` |

## Who manages what
| Piece | Managed by |
|---|---|
| GKE cluster, static IP, IAP access, budget | Terraform: `cemali/holden4ustudio-infra` |
| **Argo CD** and the **`pos-server` Application** | Terraform (Helm), same infra repo: `modules/k8s/argocd` |
| Everything in `apps/pos-server/` | Argo CD, from this repo |
| DNS record `pos` → static IP | GoDaddy (manual) |
| IAP OAuth client + secret `pos/pos-iap-oauth` | Manual (never in Git) |

## Making a change
1. Edit files under `apps/pos-server/`, commit, push to `main`.
2. Argo CD notices within about 3 minutes (or click **Refresh** in the UI) and syncs automatically.
3. Check: `kubectl get applications -n argocd` → `pos-server  Synced  Healthy`.

## Argo CD UI
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Then open https://localhost:8080 and log in as `admin`.

## Rules
- Never commit secrets. The IAP client secret lives only in the cluster secret `pos/pos-iap-oauth`.
- Don't `kubectl apply` an Argo CD Application by hand; Terraform owns it.
- Auto-sync has `prune` + `selfHeal`: manual changes in the cluster are reverted, and files deleted here are removed from the cluster.
