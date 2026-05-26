<div align="center">

# 🚀 2048 Game Deployment on Amazon EKS

### Kubernetes End-to-End Project with Monitoring Stack

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge&logo=amazonaws"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"/>
</p>

</div>

---

# 📌 Project Overview

This project demonstrates deploying a containerized **2048 Game Application** on **Amazon EKS** using Kubernetes.

The project also integrates **Prometheus** and **Grafana** for Kubernetes monitoring and observability.

---

# 🛠️ Technologies Used

- Amazon EKS
- Kubernetes
- Docker
- Helm
- Prometheus
- Grafana
- AWS Load Balancer
- kubectl
- eksctl

---

# 🏗️ Project Architecture

```text
Users
   │
   ▼
AWS Load Balancer
   │
   ▼
Kubernetes Service
   │
   ▼
2048 Game Pods
   │
   ▼
Amazon EKS Worker Nodes
   │
   ▼
Prometheus + Grafana Monitoring
```

---

# ☁️ EKS Cluster

The EKS cluster was created using `eksctl`.

## Cluster Creation Command

```bash
eksctl create cluster \
--name zakya-eks-cluster \
--region us-east-1 \
--nodegroup-name workers \
--node-type t3.medium \
--nodes 2
```

---

## 📸 EKS Cluster Overview

<p align="center">
  <img width="100%" alt="EKS Cluster" src="https://github.com/user-attachments/assets/c6674ae7-961b-40e7-87f0-ccd61c97f261"/>
</p>

---

# 🚀 Kubernetes Deployment

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: game-2048

spec:
  replicas: 2

  selector:
    matchLabels:
      app: game-2048

  template:
    metadata:
      labels:
        app: game-2048

    spec:
      containers:
      - name: game-2048
        image: marcincuber/2048-game

        ports:
        - containerPort: 80
```

---

# 📦 Running Pods

## Verify Pods

```bash
kubectl get pods
```

<p align="center">
  <img width="90%" alt="Running Pods" src="https://github.com/user-attachments/assets/71f8760b-d61f-49ef-afa5-03e13c3d7f82"/>
</p>

---

# 🌐 Kubernetes Service

## service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: game-2048-service

spec:
  selector:
    app: game-2048

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

  type: LoadBalancer
```

---

# 🔗 Exposed Services

## Verify Services

```bash
kubectl get svc
```

<p align="center">
  <img width="100%" alt="Services" src="https://github.com/user-attachments/assets/c8d97c02-f934-4892-ab45-bf2083b04a7d"/>
</p>

---

# 🎮 Running Application

The application was exposed publicly using an AWS LoadBalancer service.

<p align="center">
  <img width="100%" alt="2048 Game" src="https://github.com/user-attachments/assets/36a02cb9-2eed-469b-84e7-c14d33b2c9dd"/>
</p>

---

# 📊 Monitoring Stack

The monitoring stack was installed using Helm.

## Install Prometheus & Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack
```

---

# 📈 Grafana Dashboard

Grafana was used to visualize:
- Kubernetes Cluster Metrics
- CPU Usage
- Memory Usage
- Pod Health
- Network Traffic

<p align="center">
  <img width="100%" alt="Grafana Dashboard" src="https://github.com/user-attachments/assets/0d887ee5-a9fc-4457-9711-f5637e5cf388"/>
</p>

---

# 🔍 Monitoring Verification Commands

## Check Monitoring Pods

```bash
kubectl get pods
```

---

## Check Services

```bash
kubectl get svc
```

---

## Access Grafana Dashboard

```bash
kubectl port-forward svc/monitoring-grafana 3000:80
```

---

## Get Grafana Admin Password

```bash
kubectl get secret monitoring-grafana \
-o jsonpath="{.data.admin-password}" | base64 --decode
```

---

# 🔎 Kubernetes Verification Commands

```bash
kubectl get nodes

kubectl get deployments

kubectl get pods

kubectl get svc
```

---

# 📚 Key Learnings

- Kubernetes Deployments & Services
- Amazon EKS Cluster Management
- Kubernetes Networking
- AWS LoadBalancer Integration
- Prometheus Monitoring
- Grafana Visualization
- Kubernetes Scaling & Observability

---

# ✅ Project Outcomes

- Successfully deployed a containerized application on Amazon EKS
- Configured Kubernetes Deployments and Services
- Exposed the application publicly using AWS LoadBalancer
- Integrated Prometheus and Grafana monitoring stack
- Learned Kubernetes infrastructure monitoring and observability

---

<div align="center">

# 👩‍💻 Author

## Zakya Akram

Cloud & DevOps Engineer

Kubernetes • AWS • Docker • Terraform • CI/CD • Monitoring

</div>
