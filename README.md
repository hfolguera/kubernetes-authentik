# kubernetes-authentik

## Reference
https://raw.githubusercontent.com/goauthentik/helm/refs/heads/main/charts/authentik/values.yaml

## Deployment

k apply -f authentik-namespace.yaml

k create secret generic authentik-postgres-credentials -n authentik --from-literal=password=PASSWORD --from-literal=username=USER

helm repo add authentik https://charts.goauthentik.io
helm repo update
helm upgrade --install authentik authentik/authentik -f values.yaml -n authentik

## Post deployment tasks
After authentik has been deployed, start the initial setup at:
[https://<authentik_instance>/if/flow/initial-setup/](https://<authentik_instance>/if/flow/initial-setup/)