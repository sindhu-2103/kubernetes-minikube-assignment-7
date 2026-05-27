# Assignment 7: Deploy Frontend and Backend in Kubernetes Cluster Locally with Minikube

## 1. Project Overview

In this assignment, I deployed my previous project locally using Minikube. The project contains an Express frontend and a Flask backend. I created Docker images for both applications and deployed them in a Kubernetes cluster using Deployment and Service YAML files.

---

## 2. Start Minikube

### Commands

```bash
minikube start
minikube status
```

### Explanation

I started a local Kubernetes cluster using Minikube. Minikube allows Kubernetes applications to run locally on my computer.

Screenshot: `screenshots/01_minikube_start.png`

---

## 3. Build Docker Images

### Commands

```bash
& minikube -p minikube docker-env --shell powershell | Invoke-Expression
docker build -t assignment7-backend:latest ./backend
docker build -t assignment7-frontend:latest ./frontend
```

### Explanation

I configured Docker to use the Minikube Docker environment. Then I built the backend and frontend Docker images inside Minikube. I used `imagePullPolicy: Never` in Kubernetes YAML so Kubernetes uses the local Minikube images.

Screenshot: `screenshots/02_docker_build.png`

---

## 4. Kubernetes Deployment and Service Files

### Backend Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-backend
```

### Frontend Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30080
```

### Explanation

I created Kubernetes Deployment files for both backend and frontend. I also created Service files. The backend service is `ClusterIP` because it is accessed inside the cluster by the frontend. The frontend service is `NodePort` so it can be opened in the browser from the local machine.

Screenshot: `screenshots/03_kubectl_apply.png`

---

## 5. Check Running Deployments

### Commands

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

### Explanation

After applying the YAML files, I checked the pods, deployments, and services. Both frontend and backend pods were running successfully.

Screenshot: `screenshots/04_running_deployments.png`

---

## 6. Open the Application

### Commands

```bash
minikube service frontend-service
kubectl port-forward service/backend-service 5000:5000
```

### Explanation

I opened the frontend using the Minikube service command. I also used port forwarding to test the backend API from my browser.

Frontend URL:

```text
http://MINIKUBE_IP:30080
```

Backend API URL:

```text
http://localhost:5000/api
```

Screenshot: `screenshots/05_app_running.png`

---

## 7. GitHub Repository

### Commands

```bash
git init
git add .
git commit -m "Add Minikube Kubernetes deployment assignment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/kubernetes-minikube-assignment-7.git
git push -u origin main
```

### GitHub Repo Link

```text
https://github.com/YOUR_USERNAME/kubernetes-minikube-assignment-7
```

---

## Conclusion

In this assignment, I deployed the frontend and backend applications locally in a Kubernetes cluster using Minikube. I created Docker images, Kubernetes Deployments, Kubernetes Services, and verified that the pods and services were running successfully.
