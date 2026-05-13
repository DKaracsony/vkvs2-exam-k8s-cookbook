# Docker Commands

## Build Docker image

Use after changing application code or Dockerfile.

```bash
docker build -t dawekka/exam-app:latest .
```

Check images:

```bash
docker images
```

---

## Run container locally

Use for quick testing before Kubernetes.

```bash
docker run --name exam-app-test -p 8080:80 dawekka/exam-app:latest
```

Application will be available on:

```text
http://localhost:8080
```

---

## Stop and remove container

```bash
docker stop exam-app-test

docker rm exam-app-test
```

Force remove if container already exists:

```bash
docker rm -f exam-app-test
```

---

## Enter running container

Use for checking files inside container.

```bash
docker exec -it exam-app-test sh
```

Examples:

```bash
ls -la /app

cat /app/logs/app.log
```

Exit:

```bash
exit
```

---

## Push image to DockerHub

Login:

```bash
docker login
```

Push image:

```bash
docker push dawekka/exam-app:latest
```

Kubernetes runs Docker images, not source code directly.

---

## Common Problems

### Container name already exists

Fix:

```bash
docker rm -f exam-app-test
```

---

### Permission denied while writing files

Usually Dockerfile permissions problem.

Example fix:

```dockerfile
RUN mkdir -p /app/uploads /app/logs \
    && chmod -R 777 /app
```

Rebuild image afterwards.

---

### Check container logs

```bash
docker logs exam-app-test
```