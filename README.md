# KubeNexa – Three-Tier Application Deployment on Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web_Server-009639?logo=nginx&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)

## Project Overview

**KubeNexa** is a containerized three-tier web application deployed and managed using Kubernetes.

The project demonstrates how to deploy a real-world application using Kubernetes orchestration, service discovery, application scaling, health monitoring, network security, and resource management.

The application consists of three major layers:

- **Frontend:** Nginx serves the web application and handles incoming user requests.
- **Backend:** Python Flask handles application logic and API requests.
- **Database:** MySQL stores application data using Kubernetes StatefulSet.

The infrastructure is designed to demonstrate production-oriented Kubernetes concepts and DevOps practices.

## Architecture Diagram

```mermaid
flowchart TB
    U(["User / Browser"])
    ING["Kubernetes Ingress"]
    SVC1["Frontend Service"]
    FE["Nginx Frontend Pods"]
    SVC2["Backend Service"]
    BE["Flask Backend Pods"]
    SVC3["MySQL Headless Service"]
    DB[("MySQL StatefulSet")]
    PVC[("Persistent Volume Claim")]

    U --> ING
    ING --> SVC1
    SVC1 --> FE
    FE --> SVC2
    SVC2 --> BE
    BE --> SVC3
    SVC3 --> DB
    DB --> PVC

    CM["ConfigMaps"]
    SEC["Kubernetes Secrets"]
    NP["NetworkPolicies"]
    HPA["HPA / VPA"]
    MS["Metrics Server"]

    CM -.-> FE
    CM -.-> BE
    SEC -.-> BE
    SEC -.-> DB
    NP -.-> FE
    NP -.-> BE
    NP -.-> DB
    MS --> HPA
    HPA -.-> BE
    HPA -.-> FE
```

### Application Request Flow

1. A user accesses the application through a browser.
2. Kubernetes Ingress receives the incoming request.
3. The Frontend Service routes traffic to Nginx frontend pods.
4. Nginx communicates with the Flask backend through the Backend Service.
5. Flask processes the request and communicates with MySQL.
6. MySQL stores or retrieves application data.
7. The response travels back through the backend and frontend to the user.

## Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud environment |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| Kind | Kubernetes cluster |
| Nginx | Frontend web server |
| Python Flask | Backend application |
| MySQL | Relational database |
| YAML | Kubernetes configuration |
| Ingress | External application access |
| Metrics Server | Resource metrics |
| HPA | Horizontal Pod Autoscaling |
| VPA | Vertical Pod Autoscaling |
| NetworkPolicy | Pod-level network security |

## Kubernetes Features Implemented

### 1. Deployments
- Frontend Deployment using Nginx.
- Backend Deployment using Flask.
- Declarative application management.
- Replica management and rolling updates.

### 2. StatefulSet
- MySQL deployed using StatefulSet.
- Stable pod identity.
- Persistent storage configuration.

### 3. Services
- ClusterIP Services for internal communication.
- Service discovery using Kubernetes DNS.
- Database connectivity between backend and MySQL.

### 4. ConfigMaps and Secrets
- ConfigMaps for application configuration.
- Secrets for sensitive configuration such as database credentials.
- Separation of configuration from container images.

### 5. Health Probes
- Liveness Probes to detect unhealthy containers.
- Readiness Probes to control traffic routing.
- Startup Probes to handle application startup.

### 6. Ingress
- External HTTP access to the application.
- Routing incoming requests to Kubernetes Services.

### 7. NetworkPolicies
- Controlled communication between application tiers.
- Namespace and pod-based traffic restrictions.
- Improved network isolation.

### 8. Resource Management
- CPU and memory requests.
- CPU and memory limits.
- Resource allocation for application containers.

### 9. Autoscaling
- Horizontal Pod Autoscaler (HPA) for automatic replica scaling.
- Vertical Pod Autoscaler (VPA) for resource recommendation and management.

### 10. Metrics Server
- Collection of CPU and memory utilization metrics.
- Monitoring resource consumption.
- Supporting resource-based autoscaling.

## Project Structure

```text
KubeNexa-three-teir-application-on-k8s/
│
├── k8s/
│   ├── frontend/
│   │   ├── deployment.yml
│   │   └── service.yml
│   │
│   ├── backend/
│   │   ├── deployment.yml
│   │   ├── service.yml
│   │   └── network-policy.yml
│   │
│   ├── database/
│   │   ├── statefulset.yml
│   │   └── service.yml
│   │
│   ├── ingress/
│   │   └── ingress.yml
│   │
│   └── ...
│
├── nginx/
│
├── static/
│   └── css/
│
├── templates/
│
├── app.py
├── config.py
├── models.py
├── requirements.txt
├── dockerfile
├── docker-compose.yml
├── .dockerignore
└── README.md
```

*The directory tree illustrates the logical organization. Adjust the filenames and database folder name to match the actual repository.*

## Deployment Guide

### Prerequisites

- AWS EC2 Ubuntu instance or another Linux environment.
- Docker installed.
- kubectl installed.
- Kind installed.
- Kubernetes cluster created.
- Container images built and available to Kubernetes nodes.
- Ingress Controller and Metrics Server installed where required.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ajaylogaom1/KubeNexa-three-teir-application-on-k8s.git

cd KubeNexa-three-teir-application-on-k8s
```

### Step 2: Build Docker Images

Build the backend image using the repository Dockerfile:

```bash
docker build -t k nex a-backend:latest -f dockerfile .
```

For clarity, use a conventional image tag instead:

```bash
docker build -t kubenexa-backend:latest -f dockerfile .
```

Build or pull the frontend image according to your Nginx image configuration.

Make sure both images are accessible to the Kubernetes nodes. With Kind, local images can be loaded using:

```bash
kind load docker-image kubenexa-backend:latest --name <cluster_name>
```

Repeat for the frontend image.

### Step 3: Verify Kubernetes Cluster

```bash
kubectl cluster-info

kubectl get nodes

kubectl get namespaces
```

### Step 4: Deploy Kubernetes Resources

Apply your Kubernetes manifests:

```bash
kubectl apply -f k8s/ --recursive
```

Check deployed resources:

```bash
kubectl get pods -A

kubectl get deployments -A

kubectl get services -A
```

### Step 5: Verify Application

```bash
kubectl get pods -A -o wide

kubectl get svc -A

kubectl get ingress -A

kubectl get endpoints -A
```

Access the application using the configured Ingress address.

## Important Kubernetes Commands

### Cluster Management

```bash
kubectl cluster-info

kubectl get nodes -o wide

kubectl get namespaces

kubectl describe node <node-name>
```

### Pod Management

```bash
kubectl get pods -A

kubectl get pods -n frontend

kubectl get pods -n backend

kubectl describe pod <pod-name> -n <namespace>

kubectl delete pod <pod-name> -n <namespace>
```

### Application Logs

```bash
kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl logs <pod-name> -n <namespace> -f

kubectl logs deployment/<deployment-name> -n <namespace>
```

### Deployments and Scaling

```bash
kubectl get deployments -A

kubectl describe deployment <deployment-name> -n <namespace>

kubectl rollout status deployment/<deployment-name> -n <namespace>

kubectl rollout history deployment/<deployment-name> -n <namespace>

kubectl rollout undo deployment/<deployment-name> -n <namespace>

kubectl scale deployment <deployment-name> --replicas=3 -n <namespace>
```

### Services and Networking

```bash
kubectl get svc -A

kubectl get ingress -A

kubectl get endpoints -A

kubectl get networkpolicy -A

kubectl describe networkpolicy <policy-name> -n <namespace>
```

### ConfigMaps and Secrets

```bash
kubectl get configmaps -A

kubectl describe configmap <configmap-name> -n <namespace>

kubectl get secrets -A

kubectl describe secret <secret-name> -n <namespace>
```

Avoid displaying secret values in terminal logs or committing credentials to GitHub.

### Resource Monitoring

```bash
kubectl top nodes

kubectl top pods -A

kubectl describe pod <pod-name> -n <namespace>

kubectl get hpa -A

kubectl get vpa -A
```

### StatefulSet and Storage

```bash
kubectl get statefulsets -A

kubectl describe statefulset <statefulset-name> -n <namespace>

kubectl get pvc -A

kubectl get pv
```

## Troubleshooting Commands

| Problem | Command |
|---|---|
| Pod not starting | `kubectl describe pod <pod> -n <ns>` |
| Container crashing | `kubectl logs <pod> -n <ns> --previous` |
| Service not reachable | `kubectl get endpoints -A` |
| Ingress not working | `kubectl describe ingress <name> -n <ns>` |
| NetworkPolicy issue | `kubectl get networkpolicy -A` |
| Database connection issue | `kubectl logs <backend-pod> -n backend` |
| Metrics unavailable | `kubectl top pods -A` |
| PVC not binding | `kubectl describe pvc <pvc-name> -n <ns>` |

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Containerizing multi-tier applications using Docker.
- Deploying applications using Kubernetes.
- Understanding Deployments, StatefulSets and Services.
- Managing application configurations using ConfigMaps and Secrets.
- Implementing application health checks.
- Configuring Ingress and internal service communication.
- Implementing NetworkPolicies.
- Managing CPU and memory resources.
- Implementing horizontal and vertical autoscaling.
- Monitoring Kubernetes resource utilization.
- Troubleshooting Kubernetes application failures.

## Future Improvements

- Implement Jenkins CI/CD pipeline for automated image building and deployment.
- Integrate Prometheus and Grafana for monitoring and visualization.
- Implement centralized logging.
- Introduce Helm charts for application deployment.
- Configure TLS using cert-manager.
- Implement automated image vulnerability scanning.

## Author

**Ajay**

GitHub: https://github.com/Ajaylogaom1

Project: [KubeNexa – Three-Tier Application on Kubernetes](https://github.com/Ajaylogaom1/KubeNexa-three-teir-application-on-k8s)

---

*This project is built as a hands-on DevOps learning initiative to demonstrate containerization, Kubernetes orchestration, networking, security, resource management, and application scaling.*
