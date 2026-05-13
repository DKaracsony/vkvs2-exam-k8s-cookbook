# Kubernetes Exam Day Checklist

## Before Starting

- Open VS Code in WSL project folder
- Start Docker Desktop
- Verify Kubernetes is running
- Login to DockerHub if needed

Check:

```bash
kubectl get nodes

docker images
```

---

# 1. Copy Prepared Project

```bash
cd ~

cp -r TEMPLATE_PROJECT exam-david-karacsony

cd exam-david-karacsony

code .
```

---

# 2. Rename Important Values

Check:
- namespace
- Docker image
- NodePort
- app names if required

Search namespace occurrences:

```bash
grep -R "exam-david-karacsony" config/k8s
```

---

# 3. Build Docker Image

```bash
docker build -t dawekka/exam-app:latest .
```

Verify:

```bash
docker images | grep exam-app
```

---

# 4. Test Locally With Docker

```bash
docker rm -f exam-app-test

docker run --name exam-app-test -p 8080:80 dawekka/exam-app:latest
```

Open:

```text
http://localhost:8080
```

Verify application works.

Stop container:

```bash
docker rm -f exam-app-test
```

---

# 5. Push Image To DockerHub

```bash
docker login

docker push dawekka/exam-app:latest
```

---

# 6. Apply Kubernetes Files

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

---

# 7. Verify Kubernetes Resources

```bash
kubectl get all -n exam-david-karacsony

kubectl get pods -n exam-david-karacsony

kubectl get svc -n exam-david-karacsony

kubectl get pvc -n exam-david-karacsony

kubectl get pv
```

PVC should be:

```text
Bound
```

---

# 8. Open Application

Usually:

```text
http://localhost:30082
```

Verify:
- app works
- files/logs/messages are saved
- persistence works

---

# 9. Show Debugging Skills

Logs:

```bash
kubectl logs -n exam-david-karacsony deployment/exam-app
```

Exec into pod:

```bash
kubectl get pods -n exam-david-karacsony

kubectl exec -it POD_NAME -n exam-david-karacsony -c exam-app-container -- sh
```

Examples:

```bash
ls -la /app

cat /app/data/message.txt
```

---

# 10. Persistence Test

```bash
kubectl rollout restart deployment/exam-app -n exam-david-karacsony

kubectl rollout status deployment/exam-app -n exam-david-karacsony
```

Verify data still exists afterwards.

---

# 11. Pod Recreation Test

```bash
kubectl delete pod POD_NAME -n exam-david-karacsony
```

Deployment should automatically create a new pod.

---

# 12. Common Problems

## Namespace not found

Apply namespace first.

---

## NodePort already allocated

Use another port:
- 30080
- 30081
- 30082
- 30083
- 30084

---

## ImagePullBackOff

Push image again:

```bash
docker push dawekka/exam-app:latest
```

Then restart deployment.

---

## Wrong kubectl exec syntax

Correct:

```bash
kubectl exec -it POD_NAME -n exam-david-karacsony -c exam-app-container -- sh
```

---

# 13. Cleanup

```bash
docker rm -f exam-app-test

kubectl delete -f config/k8s/ --ignore-not-found=true

kubectl delete namespace exam-david-karacsony --ignore-not-found=true

kubectl delete pv exam-app-pv --ignore-not-found=true
```