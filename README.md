# argocd

GitOps config for the rh99arm kubeadm cluster, deployed by Argo CD.

| Application | Path | Namespace | Access |
|---|---|---|---|
| demo-web (nginx) | `app/` | nginx2argocd | NodePort 30090 |
| postgres | `postgres/` | db | ClusterIP, `postgres.db.svc.cluster.local:5432` |
| pgadmin | `pgadmin/` | db | NodePort 30080 |

## Bootstrap (once)

Secrets are NOT stored in this (public) repo. Create them by hand before the
apps sync, replacing the placeholder values:

```bash
kubectl create namespace db

kubectl -n db create secret generic postgres-auth \
  --from-literal=POSTGRES_PASSWORD='<strong-password>'

kubectl -n db create secret generic pgadmin-auth \
  --from-literal=PGADMIN_DEFAULT_EMAIL='<email>' \
  --from-literal=PGADMIN_DEFAULT_PASSWORD='<strong-password>'
```

Then register the applications:

```bash
kubectl apply -f argocd-app.yaml
kubectl apply -f argocd-postgres.yaml
kubectl apply -f argocd-pgadmin.yaml
```

## Prerequisites

- A default StorageClass (for example local-path-provisioner) so the
  PersistentVolumeClaims can bind.
- Port 30080/tcp open in firewalld to reach pgAdmin at `http://<node-ip>:30080`.

## Notes

- Argo CD `selfHeal` reverts manual `kubectl edit` changes; change files here instead.
- The pgAdmin image is pinned by digest. Update it deliberately when upgrading.
