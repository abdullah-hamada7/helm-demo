# Create the helmchart
```
helm create webapp
```

# Install the first one
```
helm install mywebapp-release webapp/
```

# Upgrade after templating
```
helm upgrade mywebapp-release webapp/ --values webapp/values.yaml
```

# Accessing it
```
minikube tunnel
```

# Create dev/prod
```
k create namespace dev
k create namespace prod
helm install mywebapp-release-dev webapp/ --values webapp/values.yaml -f webapp/values-dev.yaml -n dev
helm install mywebapp-release-prod webapp/ --values webapp/values.yaml -f webapp/values-prod.yaml -n prod
helm ls --all-namespaces
```
