# Troubleshooting Guide

## Common Issues

### Pods Not Running

**Possible Causes**
- Image not found
- Configuration error
- Insufficient resources

**Solution**

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

---

### Service Not Accessible

**Possible Causes**
- Service configuration issue
- Incorrect selector
- Ingress misconfiguration

**Solution**

```bash
kubectl get svc
kubectl get ingress
```

---

### Database Connection Failed

**Possible Causes**
- PostgreSQL pod not running
- Incorrect credentials
- Network issue

**Solution**

- Verify PostgreSQL pod status.
- Check Kubernetes Secrets.
- Verify Service configuration.

---

### Redis Connection Failed

**Solution**

- Verify Redis pod is running.
- Check Redis Service.
- Verify backend configuration.

---

## Debug Commands

```bash
kubectl get all
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
```