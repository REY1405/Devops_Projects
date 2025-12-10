# Project 1 - Kubernetes NGINX with Basic Auth, TLS & Kustomize

This project demonstrates:
- NGINX deployment serving a simple static site
- Basic auth using htpasswd secret
- TLS (placeholder for cert-manager or secret)
- Kustomize overlays (base, dev, staging, prod)
- GitHub Actions to apply to a cluster (requires kubeconfig secret)

Quick start (local kind):
1. Install kind, kubectl, kustomize
2. kind create cluster
3. kubectl apply -k overlays/dev
4. kubectl get svc, ingress
