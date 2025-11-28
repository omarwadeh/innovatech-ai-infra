# 🚀 Innovatech AI Infrastructure

> **Automated Employee Lifecycle Management on AWS EKS**

[![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://terraform.io)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)

---

## 📋 Overview

A cloud-native infrastructure project that deploys a self-service HR portal on AWS EKS for automated employee onboarding and offboarding. Built with Infrastructure as Code principles using Terraform, orchestrated by Kubernetes, and integrated with AWS Lambda for automation workflows.

### ✨ Key Features

- ✅ **Automated employee onboarding/offboarding** via Lambda functions
- ✅ **Self-service portal** (3-tier web application)
- ✅ **Infrastructure as Code** with Terraform modules
- ✅ **Kubernetes on AWS EKS** with managed node groups
- ✅ **Zero Trust Architecture** with security groups & RBAC
- ✅ **CI/CD with GitHub Actions** for infrastructure deployment

---

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    classDef user fill:#00ffff,stroke:#00ffff,color:#000
    classDef infra fill:#ff00ff,stroke:#ff00ff,color:#000
    classDef app fill:#00ff00,stroke:#00ff00,color:#000
    classDef db fill:#ffff00,stroke:#ffff00,color:#000
    classDef lambda fill:#ff0080,stroke:#ff0080,color:#000

    User[🌐 User]:::user
    LB[⚡ LoadBalancer]:::infra
    FE[📱 Frontend<br/>Nginx]:::app
    API[🔧 Backend<br/>Node.js API]:::app
    DB[(💾 PostgreSQL)]:::db
    Lambda[⚡ Lambda<br/>Automation]:::lambda
    RDS[(☁️ RDS<br/>Optional)]:::db

    User --> LB
    LB --> FE
    FE --> API
    API --> DB
    API --> Lambda
    API -.-> RDS
```

---

## 🛠️ Tech Stack

| Category | Technology | Description |
|----------|------------|-------------|
| ☁️ **Cloud** | AWS | VPC, EKS, RDS, Lambda, IAM |
| 🏗️ **IaC** | Terraform | Infrastructure provisioning |
| 🎯 **Orchestration** | Kubernetes (EKS) | Container orchestration |
| 🖥️ **Frontend** | Nginx | Static content serving |
| 🔧 **Backend** | Node.js + Express | REST API |
| 💾 **Database** | PostgreSQL | Employee data storage |
| 🔄 **CI/CD** | GitHub Actions | Automated deployments |

---

## 📁 Project Structure

```
innovatech-ai-infra/
├── infrastructure/          # Terraform IaC
│   ├── envs/dev/           # Dev environment config
│   └── modules/            # Reusable modules (VPC, EKS, RDS)
├── k8s/                    # Kubernetes manifests
│   ├── portal/             # Application deployments
│   └── rbac/               # Access control policies
├── app/                    # Application source code
│   ├── hr-api/             # Node.js backend API
│   └── portal-frontend/    # Nginx frontend
└── .github/workflows/      # CI/CD pipelines
```

---

## 🚀 Quick Start

### Prerequisites

- AWS CLI configured with appropriate credentials
- Terraform >= 1.8.5
- kubectl configured for EKS access
- Docker (for local development)

### 1️⃣ Deploy Infrastructure

```bash
cd infrastructure/envs/dev
terraform init
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

### 2️⃣ Configure kubectl

```bash
aws eks update-kubeconfig --name innovatech-dev-eks --region eu-west-1
```

### 3️⃣ Deploy Application

```bash
kubectl apply -f k8s/portal/portal-namespace.yaml
kubectl apply -f k8s/portal/portal-db-secret.yaml
kubectl apply -f k8s/portal/portal-postgres.yaml
kubectl apply -f k8s/portal/portal-frontend-configmap.yaml
kubectl apply -f k8s/portal/portal-hr-api.yaml
kubectl apply -f k8s/portal/portal-nginx.yaml
kubectl apply -f k8s/rbac/
```

### 4️⃣ Access Portal

```bash
kubectl get svc -n portal portal-frontend-svc
# Use the EXTERNAL-IP to access the portal
```

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [📐 Architecture](docs/ARCHITECTURE.md) | Detailed system architecture |
| [🔒 RBAC](k8s/rbac/) | Kubernetes access control |
| [🏗️ Terraform Modules](infrastructure/modules/) | Infrastructure modules |

---

## ✅ Requirements Coverage

| Requirement | Status | Description |
|------------|--------|-------------|
| REQ-NCA-P3-01 | ✅ | Lambda automation for onboarding |
| REQ-NCA-P3-04 | ✅ | RDS PostgreSQL database |
| REQ-NCA-FlavorB-01 | ✅ | Self-service portal implementation |
| REQ-NCA-FlavorB-02 | ✅ | 3-tier application architecture |
| REQ-NCA-FlavorB-03 | ✅ | EKS cluster deployment |
| REQ-NCA-FlavorB-04 | ✅ | Zero Trust security model |
| REQ-NCA-FlavorB-05 | ✅ | CI/CD with GitHub Actions |

---

## 📄 License

This project is for educational and demonstration purposes.

---

<div align="center">

**Built with ❤️ by Innovatech**

</div>
