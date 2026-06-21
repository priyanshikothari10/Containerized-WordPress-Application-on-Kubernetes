# WordPress on Kubernetes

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

## Project Structure

```text
wordpress-k8s-deployment/
│
├── manifests/
│   ├── namespace.yaml
│   ├── secret.example.yaml
│   ├── mysql.yaml
│   ├── wordpress.yaml
│   └── kustomization.yaml
├── .gitignore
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

### Persistent Volume Claim (PVC)
Requests persistent storage from the cluster storage class.

### Secret
Stores sensitive information such as database passwords securely.

---

## 🚀 Deployment Steps

### 1. Create a local secret file

```bash
cp manifests/secret.example.yaml manifests/secret.yaml
# Edit manifests/secret.yaml and replace both example passwords.
kubectl apply -f manifests/secret.yaml
```

### 2. Deploy the application

```bash
kubectl apply -k manifests/
kubectl rollout status deployment/mysql -n wordpress
kubectl rollout status deployment/wordpress -n wordpress
```

---

## 🔍 Verification Commands

### Check Pods

```bash
kubectl get pods -n wordpress
```

### Check Services

```bash
kubectl get svc -n wordpress
```

### Check Persistent Volumes

```bash
kubectl get pv
```

### Check Persistent Volume Claims

```bash
kubectl get pvc -n wordpress
```

### Describe Resources

```bash
kubectl describe pod <pod-name> -n wordpress
kubectl describe pvc -n wordpress
```

### View Logs

```bash
kubectl logs <pod-name> -n wordpress
```

---

## Access the Application

```bash
kubectl port-forward service/wordpress 8080:80 -n wordpress
```

Open the application:

```bash
http://localhost:8080
```

---

## Clean Up

Delete the application resources:

```bash
kubectl delete -k manifests/
kubectl delete -f manifests/secret.yaml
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
