# Review Packet

## Entry Point

backend/app.py

## Critical Execution Files

1. backend/app.py
2. k8s/backend-deployment.yaml
3. k8s/ingress.yaml

## Live Execution Flow

User → Ingress → Frontend → Backend → PostgreSQL / Redis

## Files Added

- docs/
- diagrams/
- monitoring/
- helm/
- .github/workflows/

## Files Modified

- README.md
- Kubernetes manifests

## Files Untouched

- backend/
- frontend/

## Failure Scenarios

- Backend pod failure
- Database unavailable
- Redis unavailable
- Image pull failure

## Testing Instructions

- Deploy Kubernetes manifests
- Verify all pods are running
- Verify services
- Verify ingress
- Verify autoscaling
- Verify logs

## Deployment Validation Checklist

- [ ] Backend Running
- [ ] Frontend Running
- [ ] PostgreSQL Running
- [ ] Redis Running
- [ ] Ingress Accessible
- [ ] HPA Working

## JSON Request Sample

```json
{
  "message": "Hello Kubernetes"
}
```

## JSON Response Sample

```json
{
  "status": "success"
}
```

## Screenshot Evidence

- Deployment
- Pods
- Services
- Ingress
- Terminal Output
- Folder Structure
- Monitoring
- Scaling
- Logs