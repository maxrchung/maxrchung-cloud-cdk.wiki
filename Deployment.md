```bash
# Install Docker Desktop with Kubernetes

# Build Docker image. Note that `.dockerignore` ignores the `.git` files to reduce space.
docker build -t maxrchung/maxrchung-rails .

# Push image to DockerHub
docker push maxrchung/maxrchung-rails

# Install ingress controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx

# Get Kubernetes contexts
kubectl config get-contexts

# Deploy Helm chart
helm install maxrchung-rails .

# Set hostpath https://stackoverflow.com/questions/31995584/kubernetes-volume-hostpath

```