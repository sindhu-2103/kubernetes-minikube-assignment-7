# Kubernetes Minikube Assignment 7

This repository contains my completed Assignment 7 project. I deployed the previous Express frontend and Flask backend project locally in a Kubernetes cluster using Minikube.

## Project Structure

```text
.
â”œâ”€â”€ backend
â”‚   â”œâ”€â”€ app.py
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â””â”€â”€ requirements.txt
â”œâ”€â”€ frontend
â”‚   â”œâ”€â”€ server.js
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â””â”€â”€ package.json
â”œâ”€â”€ k8s
â”‚   â”œâ”€â”€ backend-deployment.yaml
â”‚   â”œâ”€â”€ backend-service.yaml
â”‚   â”œâ”€â”€ frontend-deployment.yaml
â”‚   â””â”€â”€ frontend-service.yaml
â”œâ”€â”€ screenshots
â”œâ”€â”€ assignment_commands.txt
â”œâ”€â”€ .gitignore
â””â”€â”€ Kubernetes_Assignment_7_Submission.md
```

## Steps to Run

```bash
minikube start
& minikube -p minikube docker-env --shell powershell | Invoke-Expression
docker build -t assignment7-backend:latest ./backend
docker build -t assignment7-frontend:latest ./frontend
kubectl apply -f k8s/
kubectl get pods
kubectl get services
minikube service frontend-service
```

## Application URLs

Frontend:

```text
http://MINIKUBE_IP:30080
```

Backend API:

```text
http://localhost:5000/api
```

Use `kubectl port-forward service/backend-service 5000:5000` before opening the backend API locally.
