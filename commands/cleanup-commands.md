# Cleanup Commands

## Remove Docker test container

```bash
docker rm -f exam-app-test
```

Error:
```text
No such container
```

is safe to ignore.

---

## Delete Kubernetes resources

```bash
kubectl delete -f config/k8s/ --ignore-not-found=true
```

Use after finishing testing or before starting new project.

---

## Delete namespace manually

Use if namespace still exists:

```bash
kubectl delete namespace exam-david-karacsony --ignore-not-found=true
```

---

## Delete PersistentVolume manually

Use if PV still remains:

```bash
kubectl delete pv exam-app-pv --ignore-not-found=true
```

---

## Verify cleanup

Check namespace resources:

```bash
kubectl get all -n exam-david-karacsony
```

Check PersistentVolumes:

```bash
kubectl get pv
```

Expected:
- no resources
- or namespace not found

Both are fine.

---

## Optional Docker image cleanup

Usually not needed during practice.

Remove image:

```bash
docker rmi dawekka/exam-app:latest
```

Check images:

```bash
docker images
```

---

## Full Quick Reset

Useful before testing another project:

```bash
docker rm -f exam-app-test

kubectl delete -f config/k8s/ --ignore-not-found=true

kubectl delete namespace exam-david-karacsony --ignore-not-found=true

kubectl delete pv exam-app-pv --ignore-not-found=true
```