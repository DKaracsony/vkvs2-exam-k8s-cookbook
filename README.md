# VKVS2 Kubernetes Exam Cookbook

This repo contains short Docker and Kubernetes command notes and reusable YAML examples for the exam.

Main components:
- Namespace
- ConfigMap
- Secret
- PersistentVolume
- PersistentVolumeClaim
- Deployment
- InitContainer
- Service NodePort
- readinessProbe / livenessProbe

Use this repo when:
- copying commands during practice
- checking YAML structure
- building a new exam app from parts
- debugging Kubernetes problems

Main exam flow:
1. Build Docker image
2. Push image to DockerHub
3. Apply Kubernetes YAML files
4. Check pods, services, PVC and logs
5. Test app in browser