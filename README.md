# Local Kubernetes (Minikube) Lab & Automation

A lightweight, fully automated local Kubernetes development environment built with **Minikube**, **Docker**, and **kubectl**. Designed for quick local iteration, testing declarative manifests, and validating cluster resources.

---

## 🏗️ Architecture Overview

```text
[ Windows Host ] ──> ( kubectl / CLI )
                          │
                          ▼
             [ Minikube Single-Node Cluster ]
             ┌──────────────────────────────┐
             │ Control Plane + Worker Node  │
             │                              │
             │  ┌────────────────────────┐  │
             │  │ Service: web-app-svc   │  │
             │  └───────────┬────────────┘  │
             │              │               │
             │     ┌────────┴────────┐      │
             │     ▼                 ▼      │
             │  [Pod: Web-1]   [Pod: Web-2] │
             └──────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
* [Docker Desktop](https://www.docker.com/) running on Windows/macOS/Linux
* [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)

### Setup & Deployment

1. **Start the local cluster:**
   ```bash
   minikube start --driver=docker --cpus=2 --memory=4000
   ```

2. **Deploy application manifests:**
   ```bash
   kubectl apply -f manifests/
   ```

3. **Verify running workloads:**
   ```bash
   kubectl get pods -l app=web-app
   kubectl get svc web-app-service
   ```

4. **Access the application:**
   ```bash
   minikube service web-app-service
   ```

---

## 🧹 Teardown

To stop resources and save system memory:
```bash
minikube stop
```

To completely delete the cluster environment:
```bash
minikube delete
```