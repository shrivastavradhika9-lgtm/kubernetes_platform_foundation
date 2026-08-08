# Deployment Guide

## Prerequisites

- Docker Desktop
- Kubernetes enabled
- kubectl
- Docker installed

## Deployment Steps

### 1. Clone the Repository

```bash
git clone <repository-url>
cd kubernetes-platform-foundation
```

### 2. Build Docker Images

```bash
docker build -t backend ./backend
docker build -t frontend ./frontend
```

### 3. Apply Kubernetes Manifests

```bash
kubectl apply -f k8s/
```

### 4. Verify Resources

```bash
kubectl get pods
kubectl get services
kubectl get ingress
```

### 5. Access the Application

Open the application using the configured Ingress or NodePort.

## Expected Result

- All pods should be in the Running state.
- Services should be accessible.
- Backend should communicate successfully with PostgreSQL and Redis.