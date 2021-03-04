```bash
# Web UI documentation: https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

# Add UI to Kubernetes
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml

# Allow access to UI
kubectl proxy

# Go to http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

# List secrets
kubectl describe secret -n kube-system

# Locate and copy service-account-token

# Login to dashboard
```