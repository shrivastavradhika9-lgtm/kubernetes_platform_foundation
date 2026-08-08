# Kubernetes Architecture Diagram

```text
                    Internet
                        │
                Ingress Controller
                        │
          ┌─────────────┴─────────────┐
          │                           │
     Frontend Service          Backend Service
          │                           │
          │                  ┌────────┴────────┐
          │                  │                 │
          │              PostgreSQL        Redis
          │
     Kubernetes Cluster
```

## Description

- Users access the application through the Ingress Controller.
- The Ingress routes traffic to the Frontend.
- The Frontend communicates with the Backend API.
- The Backend interacts with PostgreSQL for persistent data and Redis for caching.
- All services run inside the Kubernetes cluster.