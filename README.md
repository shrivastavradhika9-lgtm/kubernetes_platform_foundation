# Kubernetes Platform Foundation

## Overview

The Kubernetes Platform Foundation project demonstrates a production-style Kubernetes deployment for a generic distributed web application. The project focuses on reproducibility, infrastructure automation, documentation, monitoring, and operational best practices.

## Features

- Frontend application
- Python Flask Backend API
- PostgreSQL Database
- Redis Cache
- Kubernetes Deployments
- Services
- Ingress
- Persistent Volume Claims
- Horizontal Pod Autoscaler (HPA)
- Helm Chart
- Monitoring Documentation
- GitHub Actions CI Workflow

## Technology Stack

- Python (Flask)
- HTML / Frontend
- Docker
- Kubernetes
- PostgreSQL
- Redis
- Helm
- Prometheus
- Grafana
- GitHub Actions

## Project Structure

```
backend/
frontend/
k8s/
helm/
monitoring/
docs/
diagrams/
review_packets/
.github/
README.md
```

## Prerequisites

- Docker Desktop
- Kubernetes enabled
- kubectl
- Python 3.x

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd kubernetes-platform-foundation
```

Install backend dependencies:

```bash
cd backend
pip install -r requirements.txt
```

## Deployment

Build Docker images:

```bash
docker build -t backend ./backend
docker build -t frontend ./frontend
```

Deploy Kubernetes resources:

```bash
kubectl apply -f k8s/
```

Verify deployment:

```bash
kubectl get pods
kubectl get services
kubectl get ingress
```

## Monitoring

The project includes configuration and documentation for:

- Prometheus
- Grafana

## Documentation

The `docs` folder contains:

- Architecture
- Deployment Guide
- Operations Guide
- Troubleshooting Guide
- Security Guide

## Review Packet

The `review_packets` folder contains:

- Review Packet
- Code Review Files
- Evidence Screenshots

## Future Improvements

- Enable TLS using cert-manager
- Configure AlertManager
- Add complete Helm templates
- Implement automated deployment to a Kubernetes cluster

## Author

Radhika Shrivastav