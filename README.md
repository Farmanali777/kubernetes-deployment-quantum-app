# 🚀 Kubernetes Deployment of Quantum Drug Discovery Platform

This project demonstrates a real-world DevOps workflow by deploying a containerized Quantum Machine Learning (QEML) application on Kubernetes using a Kind cluster.

---

## 🧠 Project Overview

The application is a **Quantum Drug Discovery Platform** built using machine learning concepts and deployed using modern DevOps tools.

This project showcases:

* Containerization using Docker
* Kubernetes deployment and service exposure
* Troubleshooting real-world networking issues
* End-to-end application deployment

---

## 🧱 Architecture

* Dockerized Flask-based ML Application
* Kubernetes Cluster (Kind)
* Deployment (Replica management)
* NodePort Service (External access)
* Namespace isolation

---

## ⚙️ Technologies Used

* Docker
* Kubernetes (kubectl, kind)
* Python (Flask)
* AWS EC2 (Ubuntu)

---

## 📦 Kubernetes Resources

| File            | Description                |
| --------------- | -------------------------- |
| namespace.yaml  | Creates isolated namespace |
| deployment.yaml | Manages application pods   |
| service.yaml    | Exposes app via NodePort   |

---

## 🚀 Deployment Steps

### 1️⃣ Apply Kubernetes Configuration

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

---

## 🌐 Access Application

```bash
http://<PUBLIC-IP>:8000
```

---

## 🔍 Features

* Scalable deployment using replicas
* Kubernetes Service exposure (NodePort)
* Namespace-based isolation
* Real-time debugging and issue resolution
* Clean and structured deployment

---

## 🛠️ Challenges & Fixes

* ❌ Port mismatch issue (8080 vs 8000)

* ✅ Fixed by aligning container port with service targetPort

* ❌ Multiple deployments due to naming error

* ✅ Fixed by cleaning incorrect deployment

---

## 🧠 Key Learning Outcomes

* Kubernetes Deployment & Service configuration
* Debugging container networking issues
* Managing replicas and scaling
* Working with namespaces
* Git & GitHub project management

---

## 👨‍💻 Author

**Farman Ali**
Aspiring DevOps & Cloud Engineer
Passionate about Kubernetes, Cloud, and Automation

---

## ⭐ Project Status

✅ Completed and functional
🚀 Ready for production improvements (Ingress, CI/CD, Helm)
