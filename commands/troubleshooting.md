# Troubleshooting

## Namespace not found

Example:

```text
Error from server (NotFound): namespaces "exam-david-karacsony" not found
```

Cause:
- YAML files applied in wrong order

Fix:

```bash
kubectl apply -f config/k8s/namespace.yaml
```

Then apply remaining files.

---

## NodePort already allocated

Example:

```text
provided port is already allocated
```

Fix:

Change:

```yaml
nodePort: 30082
```

to another port.

Examples:
- 30080
- 30081
- 30082
- 30083
- 30084

Reapply service:

```bash
kubectl apply -f config/k8s/service.yaml
```

---

## ImagePullBackOff

Cause:
- image not pushed to DockerHub
- wrong image name in deployment

Fix:

```bash
docker push dawekka/exam-app:latest
```

Then restart deployment:

```bash
kubectl rollout restart deployment/exam-app -n exam-david-karacsony
```

---

## Container already exists

Example:

```text
Conflict. The container name is already in use.
```

Fix:

```bash
docker rm -f exam-app-test
```

---

## Permission denied while writing files

Example:
- upload fails
- logs cannot be created
- file_put_contents fails

Usually Dockerfile permission issue.

Example fix:

```dockerfile
RUN mkdir -p /app/uploads /app/logs \
    && chmod -R 777 /app
```

Rebuild image afterwards.

---

## Wrong kubectl exec command

Wrong:

```bash
kubectl exec -it exam-david-karacsony POD_NAME
```

Correct:

```bash
kubectl exec -it POD_NAME -n exam-david-karacsony -c exam-app-container -- sh
```

---

## PVC stuck in Pending

Check:
- PV exists
- sizes match
- access modes match

Commands:

```bash
kubectl get pv

kubectl get pvc -n exam-david-karacsony

kubectl describe pvc exam-app-pvc -n exam-david-karacsony
```

---

## Pod CrashLoopBackOff

Check logs:

```bash
kubectl logs POD_NAME -n exam-david-karacsony
```

Check pod details:

```bash
kubectl describe pod POD_NAME -n exam-david-karacsony
```

---

## Browser page not opening

Check service:

```bash
kubectl get svc -n exam-david-karacsony
```

Check pod:

```bash
kubectl get pods -n exam-david-karacsony
```

Alternative access:

```bash
kubectl port-forward -n exam-david-karacsony service/exam-app-service 8080:80
```

Open:

```text
http://localhost:8080
```

---

## Apache warning

Example:

```text
Could not reliably determine the server's fully qualified domain name
```

Safe to ignore.

Not a fatal error.