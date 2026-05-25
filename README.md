# Kubernetes Nginx Deployment

## Project Overview

Deploying an Nginx application on Kubernetes using Deployment and Service resources.

## Resources Used

- Deployment
- Service
- Pods
- ReplicaSets

## Technologies

- Kubernetes
- Docker
- YAML
- Linux

## Deployment

Apply Deployment:

```bash
kubectl apply -f deployment.yaml
```

Apply Service:

```bash
kubectl apply -f service.yaml
```

Verify Pods:

```bash
kubectl get pods
```

Verify Service:

```bash
kubectl get svc
```

## Architecture

User → Service → Pods → Nginx Container
