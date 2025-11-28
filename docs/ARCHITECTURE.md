# 📐 Innovatech AI Infrastructure - Architecture

> Detailed technical architecture documentation for the Employee Lifecycle Management System

---

## 📑 Table of Contents

1. [System Overview](#-system-overview)
2. [AWS Infrastructure](#-aws-infrastructure)
3. [EKS Cluster Architecture](#-eks-cluster-architecture)
4. [Application Flow](#-application-flow)
5. [Data Flow: Employee Onboarding](#-data-flow-employee-onboarding)
6. [Security Architecture](#-security-architecture)
7. [Components](#-components)
8. [Deployment Pipeline](#-deployment-pipeline)
9. [High Availability Strategy](#-high-availability-strategy)
10. [Cost Management](#-cost-management)
11. [Requirements Mapping](#-requirements-mapping)

---

## 🎯 System Overview

The Innovatech AI Infrastructure provides an automated employee lifecycle management system built on AWS. The platform enables HR teams to onboard and offboard employees through a self-service portal, with automated provisioning workflows powered by AWS Lambda.

### Design Principles

| Principle | Implementation |
|-----------|---------------|
| 🔒 **Zero Trust** | Network segmentation, security groups, RBAC |
| ⚡ **High Availability** | Multi-AZ deployment, load balancing |
| 💰 **Cost Optimization** | Right-sized instances, single NAT gateway |
| 🏗️ **Infrastructure as Code** | Terraform modules for reproducibility |
| 🔄 **Automation** | CI/CD pipelines, Lambda functions |

---

## ☁️ AWS Infrastructure

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    classDef internet fill:#00ffff,stroke:#00ffff,color:#000
    classDef public fill:#ff00ff,stroke:#ff00ff,color:#000
    classDef private fill:#00ff00,stroke:#00ff00,color:#000
    classDef data fill:#ffff00,stroke:#ffff00,color:#000

    subgraph Internet
        USER[🌐 Internet]:::internet
    end

    subgraph VPC["VPC: 10.20.0.0/16"]
        IGW[🚪 Internet Gateway]:::public
        
        subgraph Public["Public Subnets"]
            NAT[🔀 NAT Gateway]:::public
            LB[⚡ Load Balancer]:::public
        end
        
        subgraph Private["Private Subnets"]
            EKS[🎯 EKS Worker Nodes]:::private
            RDS[(💾 RDS PostgreSQL)]:::data
        end
    end

    USER --> IGW
    IGW --> LB
    LB --> EKS
    EKS --> NAT
    NAT --> IGW
    EKS --> RDS
```

### Network Configuration

| Component | CIDR / Details | Availability Zones |
|-----------|---------------|-------------------|
| **VPC** | `10.20.0.0/16` | eu-west-1a, 1b, 1c |
| **Public Subnet 1** | `10.20.1.0/24` | eu-west-1a |
| **Public Subnet 2** | `10.20.2.0/24` | eu-west-1b |
| **Public Subnet 3** | `10.20.3.0/24` | eu-west-1c |
| **Private Subnet 1** | `10.20.11.0/24` | eu-west-1a |
| **Private Subnet 2** | `10.20.12.0/24` | eu-west-1b |
| **Private Subnet 3** | `10.20.13.0/24` | eu-west-1c |

### Key Infrastructure Components

- **Internet Gateway**: Ingress for public traffic
- **NAT Gateway**: Egress for private subnet resources (single, cost-optimized)
- **Load Balancer**: AWS ELB for frontend traffic distribution

---

## 🎯 EKS Cluster Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    classDef control fill:#00ffff,stroke:#00ffff,color:#000
    classDef node fill:#ff00ff,stroke:#ff00ff,color:#000
    classDef app fill:#00ff00,stroke:#00ff00,color:#000
    classDef db fill:#ffff00,stroke:#ffff00,color:#000

    subgraph EKS["EKS Cluster: innovatech-dev-eks"]
        CP[🎛️ Control Plane<br/>Managed by AWS]:::control
        
        subgraph Nodes["Worker Nodes (t3.medium)"]
            N1[📦 Node 1]:::node
            N2[📦 Node 2]:::node
        end
        
        subgraph Portal["Namespace: portal"]
            FE[📱 Frontend<br/>Nginx:80]:::app
            API[🔧 Backend<br/>Node.js:3000]:::app
            DB[(💾 PostgreSQL<br/>:5432)]:::db
        end
    end

    CP --> N1
    CP --> N2
    N1 & N2 --> Portal
```

### Cluster Configuration

| Setting | Value |
|---------|-------|
| **Cluster Name** | `innovatech-dev-eks` |
| **Kubernetes Version** | 1.29 |
| **Node Instance Type** | t3.medium |
| **Node Count** | 2 (min: 1, max: 3) |
| **Capacity Type** | ON_DEMAND |
| **IRSA** | Enabled |
| **Public Endpoint** | Enabled (dev environment) |

---

## 🔄 Application Flow

```mermaid
%%{init: {'theme':'dark'}}%%
sequenceDiagram
    autonumber
    participant U as 🌐 User
    participant LB as ⚡ LoadBalancer
    participant N as 📱 Nginx
    participant A as 🔧 API
    participant DB as 💾 PostgreSQL
    participant L as ⚡ Lambda

    U->>LB: HTTP Request
    LB->>N: Route to Frontend
    N->>U: Serve Static Content
    U->>N: API Call (/onboard)
    N->>A: Proxy to Backend
    A->>DB: Query/Insert Data
    DB-->>A: Result
    A->>L: Trigger Automation
    L-->>A: Automation Status
    A-->>N: JSON Response
    N-->>U: Display Result
```

---

## 📊 Data Flow: Employee Onboarding

```mermaid
%%{init: {'theme':'dark'}}%%
sequenceDiagram
    autonumber
    participant HR as 👤 HR User
    participant FE as 📱 Frontend
    participant API as 🔧 API Server
    participant DB as 💾 PostgreSQL
    participant L as ⚡ Lambda
    participant CW as 📊 CloudWatch

    HR->>FE: 1. Submit onboard form
    FE->>API: 2. POST /onboard
    API->>DB: 3. INSERT/UPSERT employee
    DB-->>API: 4. Return employee record
    API->>L: 5. Trigger hr-onboard Lambda
    L->>CW: 6. Log automation
    L-->>API: 7. Automation status
    API-->>FE: 8. Success response
    FE-->>HR: 9. Display confirmation
```

### Onboarding Process Steps

1. **Form Submission**: HR user fills employee details (name, email, department, role)
2. **API Request**: Frontend sends POST request to `/onboard` endpoint
3. **Database Operation**: UPSERT employee record (insert or update on conflict)
4. **Lambda Trigger**: API invokes Lambda function via Function URL
5. **Automation Logging**: Lambda logs to CloudWatch
6. **Response**: Success/failure status returned to user

---

## 🔒 Security Architecture

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    classDef untrusted fill:#ff0080,stroke:#ff0080,color:#000
    classDef dmz fill:#00ffff,stroke:#00ffff,color:#000
    classDef app fill:#00ff00,stroke:#00ff00,color:#000
    classDef data fill:#ffff00,stroke:#ffff00,color:#000

    subgraph Untrusted["🌐 Internet (Untrusted)"]
        USER[External Users]:::untrusted
    end

    SG1[🔒 Security Group: LB]

    subgraph DMZ["🔒 DMZ Zone"]
        LB[LoadBalancer]:::dmz
        NAT[NAT Gateway]:::dmz
    end

    NP[🛡️ NetworkPolicy]

    subgraph App["🛡️ Application Zone"]
        FE[Frontend Pod]:::app
        API[Backend Pod]:::app
    end

    SG2[🔒 Security Group: RDS]

    subgraph Data["🔐 Data Zone"]
        RDS[(RDS PostgreSQL)]:::data
        PDB[(Pod Database)]:::data
    end

    USER --> SG1
    SG1 --> DMZ
    DMZ --> NP
    NP --> App
    App --> SG2
    SG2 --> Data
```

### Security Controls

| Layer | Control | Implementation |
|-------|---------|---------------|
| **Network** | Security Groups | EKS nodes, RDS, LoadBalancer |
| **Cluster** | Network Policies | Pod-to-pod restrictions |
| **Identity** | IAM Roles | EKS IRSA, Lambda execution role |
| **Access** | RBAC | platform-admin, portal-developer roles |

### RBAC Configuration

| Role | Scope | Permissions |
|------|-------|-------------|
| **platform-admin** | Cluster-wide | Full cluster-admin access |
| **portal-developer** | Namespace: portal | pods, services, deployments, secrets |

---

## 📦 Components

| Component | Technology | Purpose | Port | Image |
|-----------|-----------|---------|------|-------|
| **Frontend** | Nginx 1.27 | Static UI serving | 80 | `nginx:1.27-alpine` |
| **Backend** | Node.js | REST API | 3000 | `omarwadeh/portal-hr-api:v2` |
| **Database** | PostgreSQL 15 | Pod storage | 5432 | `postgres:15-alpine` |
| **RDS** | PostgreSQL | External DB (optional) | 5432 | Managed service |
| **Lambda** | Node.js | Automation workflows | - | Custom function |

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check (DB connectivity) |
| `/employees` | GET | List all employees |
| `/onboard` | POST | Onboard new employee |
| `/offboard` | POST | Offboard employee |

---

## 🚀 Deployment Pipeline

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    classDef git fill:#00ffff,stroke:#00ffff,color:#000
    classDef ci fill:#ff00ff,stroke:#ff00ff,color:#000
    classDef infra fill:#00ff00,stroke:#00ff00,color:#000
    classDef deploy fill:#ffff00,stroke:#ffff00,color:#000

    GIT[📝 Git Push]:::git
    GHA[⚙️ GitHub Actions]:::ci
    TF[🏗️ Terraform]:::infra
    AWS[☁️ AWS Resources]:::infra
    K8S[🎯 kubectl apply]:::deploy
    APP[🚀 Running App]:::deploy

    GIT --> GHA
    GHA --> TF
    TF --> AWS
    GHA --> K8S
    K8S --> APP
```

### Pipeline Stages

1. **Trigger**: Push to `main` branch or PR on `infrastructure/**`
2. **AWS Auth**: OIDC-based credentials (no static keys)
3. **Terraform Init**: Initialize backend and providers
4. **Terraform Plan**: Preview infrastructure changes
5. **Terraform Apply**: Deploy changes (main branch only)
6. **Kubernetes Deploy**: Apply manifests to EKS cluster

---

## ⚡ High Availability Strategy

### Current Implementation

| Component | Strategy | Status |
|-----------|----------|--------|
| **VPC** | Multi-AZ (3 AZs) | ✅ Implemented |
| **EKS Nodes** | Spread across AZs | ✅ Implemented |
| **LoadBalancer** | AWS-managed | ✅ Implemented |
| **RDS** | Single-AZ | ⚠️ Cost optimization |
| **Pod Replicas** | 1 replica | ⚠️ Scalable to 3+ |

### Future Enhancements

- [ ] Enable RDS Multi-AZ for production
- [ ] Increase pod replicas for high traffic
- [ ] Implement PodDisruptionBudgets
- [ ] Add horizontal pod autoscaling (HPA)
- [ ] Configure cluster autoscaler

---

## 💰 Cost Management

### Current Resource Sizing

| Resource | Type | Quantity | Est. Monthly Cost |
|----------|------|----------|-------------------|
| **EKS Cluster** | Control plane | 1 | ~$72 |
| **EC2 Nodes** | t3.medium | 2 | ~$60 |
| **NAT Gateway** | Single | 1 | ~$32 |
| **RDS** | db.t3.micro | 1 | ~$15 |
| **LoadBalancer** | Classic/NLB | 1 | ~$18 |
| | | **Total** | **~$197/month** |

### Cost Optimization Decisions

| Decision | Rationale |
|----------|-----------|
| Single NAT Gateway | Shared egress reduces cost |
| t3.medium nodes | Right-sized for workload |
| db.t3.micro RDS | Minimal for dev environment |
| Single-AZ RDS | Cost savings (enable Multi-AZ for prod) |
| ON_DEMAND capacity | Predictable pricing |

---

## ✅ Requirements Mapping

| Requirement | Status | Implementation Details |
|------------|--------|------------------------|
| **REQ-NCA-P3-01** | ✅ | Lambda function for automated onboarding/offboarding |
| **REQ-NCA-P3-02** | ✅ | VPC with public/private subnets |
| **REQ-NCA-P3-03** | ✅ | EKS managed node groups |
| **REQ-NCA-P3-04** | ✅ | RDS PostgreSQL in private subnet |
| **REQ-NCA-FlavorB-01** | ✅ | Self-service portal with onboard/offboard forms |
| **REQ-NCA-FlavorB-02** | ✅ | 3-tier architecture (Frontend → API → Database) |
| **REQ-NCA-FlavorB-03** | ✅ | Kubernetes deployment on AWS EKS |
| **REQ-NCA-FlavorB-04** | ✅ | Security groups, RBAC, network segmentation |
| **REQ-NCA-FlavorB-05** | ✅ | GitHub Actions CI/CD pipeline |
| **REQ-NCA-FlavorB-06** | ✅ | Infrastructure as Code with Terraform |
| **REQ-NCA-FlavorB-07** | ✅ | IRSA for secure pod-to-AWS communication |

---

## 📚 Related Documentation

- [📖 README](../README.md) - Project overview and quick start
- [🔒 RBAC Configuration](../k8s/rbac/) - Kubernetes access control
- [🏗️ Terraform Modules](../infrastructure/modules/) - Infrastructure components
- [📦 Application Code](../app/) - Frontend and backend source

---

<div align="center">

**Last Updated**: November 2024

</div>
