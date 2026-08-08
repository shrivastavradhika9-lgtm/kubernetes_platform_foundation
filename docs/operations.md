# Operations Guide

## Daily Checks

- Verify all pods are running.
- Check Kubernetes services.
- Verify Ingress accessibility.
- Monitor CPU and memory usage.

## Useful Commands

### View Pods

```bash
kubectl get pods
```

### View Services

```bash
kubectl get svc
```

### View Deployments

```bash
kubectl get deployments
```

### View Logs

```bash
kubectl logs <pod-name>
```

### Restart a Deployment

```bash
kubectl rollout restart deployment backend-deployment
```

## Monitoring

- Monitor pod health.
- Monitor resource utilization.
- Monitor application logs.

## Backup

- Regularly back up the PostgreSQL database.
- Verify Persistent Volume data integrity.

## Recovery

- Restart failed pods.
- Reapply Kubernetes manifests if necessary.
- Restore database from backup when required.