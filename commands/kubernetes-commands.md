# Kubernetes Commands

## Apply Kubernetes files

Recommended order:

```bash
kubectl apply -f config/k8s/namespace.yaml

kubectl apply -f config/k8s/pv.yaml

kubectl apply -f config/k8s/configmap.yaml

kubectl apply -f config/k8s/secret.yaml

kubectl apply -f config/k8s/pvc.yaml

kubectl apply -f config/k8s/deployment.yaml

kubectl apply -f config/k8s/service.yaml
```

Apply whole folder:

```bash
kubectl apply -f config/k8s/
```

---

## Check resources

All resources:

```bash
kubectl get all -n exam-david-karacsony
```

Pods:

```bash
kubectl get pods -n exam-david-karacsony
```

Services:

```bash
kubectl get svc -n exam-david-karacsony
```

ConfigMaps:

```bash
kubectl get configmap -n exam-david-karacsony
```

Secrets:

```bash
kubectl get secret -n exam-david-karacsony
```

PVC:

```bash
kubectl get pvc -n exam-david-karacsony
```

PV:

```bash
kubectl get pv
```

Namespaces:

```bash
kubectl get namespaces
```

---

## Describe resources

Use for debugging.

Pod:

```bash
kubectl describe pod POD_NAME -n exam-david-karacsony
```

Deployment:

```bash
kubectl describe deployment exam-app -n exam-david-karacsony
```

Service:

```bash
kubectl describe service exam-app-service -n exam-david-karacsony
```

PVC:

```bash
kubectl describe pvc exam-app-pvc -n exam-david-karacsony
```

---

## Logs

Deployment logs:

```bash
kubectl logs -n exam-david-karacsony deployment/exam-app
```

InitContainer logs:

```bash
kubectl logs -n exam-david-karacsony deployment/exam-app -c prepare-storage
```

Specific pod logs:

```bash
kubectl logs POD_NAME -n exam-david-karacsony
```

---

## Enter pod container

Get pod name:

```bash
kubectl get pods -n exam-david-karacsony
```

Enter container:

```bash
kubectl exec -it POD_NAME -n exam-david-karacsony -c exam-app-container -- sh
```

Examples:

```bash
ls -la /app

cat /app/data/message.txt
```

Exit:

```bash
exit
```

---

## Restart deployment

Use after pushing new Docker image.

Restart:

```bash
kubectl rollout restart deployment/exam-app -n exam-david-karacsony
```

Check rollout:

```bash
kubectl rollout status deployment/exam-app -n exam-david-karacsony
```

---

## Delete pod

Deployment should automatically create a new pod.

```bash
kubectl delete pod POD_NAME -n exam-david-karacsony
```

---

## Port Forwarding

Use if NodePort does not work.

```bash
kubectl port-forward -n exam-david-karacsony service/exam-app-service 8080:80
```

Open:

```text
http://localhost:8080
```

---

## Common Problems

### Namespace not found

Cause:
- files applied in wrong order

Fix:
- apply namespace first

---

### ImagePullBackOff

Cause:
- image not pushed to DockerHub

Fix:

```bash
docker push dawekka/exam-app:latest
```

Restart deployment afterwards.

---

### NodePort already allocated

Change:

```yaml
nodePort: 30082
```

to another port.

Example ports:
- 30080
- 30081
- 30082
- 30083
- 30084

---

### PVC stuck in Pending

Check:
- PV exists
- storage size matches
- access modes match

---

### Pod CrashLoopBackOff

Check logs:

```bash
kubectl logs POD_NAME -n exam-david-karacsony
```

Check describe:

```bash
kubectl describe pod POD_NAME -n exam-david-karacsony
```