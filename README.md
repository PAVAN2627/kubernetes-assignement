# Flask-Node Docker App with Kubernetes

A full-stack application with Flask backend and Node.js frontend, deployed on Kubernetes using Minikube.

---

## Kubernetes Deployment Guide

### 1. Create and Apply YAML Files

```bash
minikube start
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
```

![Creating and Applying YAML Files](public/one%20.png)

---

### 2. View Running Services and Dashboard Command

```bash
kubectl get services
kubectl get pods
minikube dashboard
```

![Running Services and Dashboard](public/two.png)

---

### 3. Open Frontend

```bash
minikube service frontend-service
```

![Frontend Open](public/three.png)

---

### 4. Send Data - Backend Working Successfully

![Data Sent Successfully - Backend Working](public/four.png)

---

### 5. Minikube Dashboard

![Minikube Dashboard](public/five.png)

---

### 6. All Deployments, Pods and Replicas

```bash
kubectl get deployments
kubectl get pods
kubectl get replicasets
```

![All Deployments, Pods and Replicas](public/six.png)
