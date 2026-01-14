https://raw.githubusercontent.com/goauthentik/helm/refs/heads/main/charts/authentik/values.yaml



k apply -f authentik-namespace.yaml

k create secret generic authentik-postgres-credentials -n authentik --from-literal=password=PASSWORD --from-literal=username=USER

helm repo add authentik https://charts.goauthentik.io
helm repo update
helm upgrade --install authentik authentik/authentik -f values.yaml -n authentik
