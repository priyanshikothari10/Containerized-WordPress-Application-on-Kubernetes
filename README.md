# 🚀 WordPress Deployment on Kubernetes

## 📖 Project Overview

This project demonstrates the deployment of a **WordPress application with a MySQL backend on Kubernetes**. The application is configured using Kubernetes resources such as Deployments, Services, Persistent Volumes (PV), Persistent Volume Claims (PVC), and Secrets.

The goal of this project was to gain hands-on experience with Kubernetes concepts and understand how stateful applications are deployed, managed, and scaled in a containerized environment.

---

## 🎯 Objectives

- Deploy a WordPress application on Kubernetes
- Configure a MySQL database backend
- Manage persistent storage using PV and PVC
- Secure sensitive credentials using Kubernetes Secrets
- Expose applications using Kubernetes Services
- Learn application scaling and troubleshooting
- Understand real-world Kubernetes deployment workflows

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|----------|
| Kubernetes | Container orchestration |
| Docker | Containerized application images |
| WordPress | Content Management System |
| MySQL | Database backend |
| YAML | Kubernetes resource definitions |
| Linux | Operating System |
| AWS EC2 | Kubernetes cluster hosting |

---

## 🏗️ Architecture

```
                    User
                      │
                      ▼
              NodePort Service
                      │
                      ▼
              WordPress Pod(s)
                      │
                      ▼
                MySQL Service
                      │
                      ▼
                 MySQL Pod
                      │
                      ▼
         Persistent Volume Claim
                      │
                      ▼
             Persistent Volume
```

---

## 📂 Project Structure

```text
wordpress-k8s-deployment/
│
├── manifests/
│   ├── secret.yaml
│   ├── pv.yaml
│   ├── pvc.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── wordpress-deployment.yaml
│   └── wordpress-service.yaml
│
├── screenshots/
│   ├── wordpress-homepage.png
│   ├── pods-running.png
│   ├── services.png
│   ├── pv-pvc-status.png
│   └── scaling-demo.png
│
├── docs/
│   └── deployment-steps.md
│
└── README.md
```

---

## ☸️ Kubernetes Resources Used

### Deployment
Used to manage and maintain application pods.

- WordPress Deployment
- MySQL Deployment

### Service
Provides networking and communication between components.

- WordPress Service
- MySQL Service

### Persistent Volume (PV)
Provides persistent storage for MySQL data.

### Persistent Volume Claim (PVC)
Requests storage from the Persistent Volume.

### Secret
Stores sensitive information such as database passwords securely.

---

## 🚀 Deployment Steps

### 1. Create Kubernetes Secret

```bash
kubectl apply -f secret.yaml
```

### 2. Create Persistent Storage

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

### 3. Deploy MySQL

```bash
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
```

### 4. Deploy WordPress

```bash
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f wordpress-service.yaml
```

---

## 🔍 Verification Commands

### Check Pods

```bash
kubectl get pods
```

### Check Services

```bash
kubectl get svc
```

### Check Persistent Volumes

```bash
kubectl get pv
```

### Check Persistent Volume Claims

```bash
kubectl get pvc
```

### Describe Resources

```bash
kubectl describe pod <pod-name>
kubectl describe pvc
kubectl describe pv
```

### View Logs

```bash
kubectl logs <pod-name>
```

---

## 📈 Scaling the Application

Scale WordPress deployment to 3 replicas:

```bash
kubectl scale deployment wordpress --replicas=3
```

Verify scaling:

```bash
kubectl get pods
```

---

## 🔄 Rolling Updates

Update the WordPress image:

```bash
kubectl set image deployment/wordpress wordpress=wordpress:latest
```

Check rollout status:

```bash
kubectl rollout status deployment/wordpress
```

View rollout history:

```bash
kubectl rollout history deployment/wordpress
```

---

## 🎓 Key Learning Outcomes

Through this project, I gained practical experience in:

- Kubernetes Architecture
- Pod Management
- Deployments and ReplicaSets
- Service Networking
- Persistent Storage Management
- Secrets Management
- Stateful Application Deployment
- Scaling Applications
- Rolling Updates
- Kubernetes Troubleshooting
- Containerized Application Deployment

---

## 💡 Challenges Faced

During this project, I encountered and resolved several real-world Kubernetes issues, including:

- PVC Pending State
- Pod CrashLoopBackOff Errors
- Service Connectivity Problems
- MySQL Startup Issues
- Persistent Storage Configuration
- NodePort Access Troubleshooting

These challenges helped me better understand Kubernetes debugging and troubleshooting techniques.

---


## 🌟 Future Improvements

- Deploy using Helm Charts
- Configure Ingress Controller
- Automate deployment using GitHub Actions
- Deploy on Amazon EKS
- Implement Monitoring with Prometheus and Grafana
- Add SSL/TLS using Cert Manager
- Configure Horizontal Pod Autoscaling (HPA)

---

## 👩‍💻 Author

**Priyanshi Kothari**

B.Tech – Artificial Intelligence & Data Science

Arya College of Engineering & IT, Jaipur

### Areas of Interest

- ☁️ Cloud Computing
- ⚙️ DevOps
- ☸️ Kubernetes
- 🐳 Docker
- AWS
- CI/CD Automation

---

## ⭐ Acknowledgements

This project was built as part of my hands-on learning journey in Kubernetes, Cloud Computing, and DevOps to understand how modern applications are deployed and managed in production environments.
