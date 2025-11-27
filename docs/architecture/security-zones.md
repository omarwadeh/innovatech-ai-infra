# Security Zones Diagram

This document defines the security zones and trust boundaries for the Innovatech AI Infrastructure, implementing Zero Trust architecture principles.

## Security Zones Overview

```mermaid
flowchart TB
    subgraph Untrusted["🔴 UNTRUSTED ZONE"]
        Internet["🌐 Internet<br/>Untrusted Traffic"]
    end

    subgraph DMZ["🟡 DMZ ZONE (Public Subnets)"]
        IGW["Internet Gateway"]
        LB["LoadBalancer<br/>AWS ELB<br/>Port: 80"]
        NAT["NAT Gateway"]
    end

    subgraph Trusted["🟢 TRUSTED ZONE (Private Subnets)"]
        subgraph EKSZone["🔵 EKS Security Zone"]
            subgraph PresentationTier["Presentation Tier"]
                Frontend["Nginx Frontend<br/>Pod: portal-frontend<br/>Port: 80"]
            end
            
            subgraph ApplicationTier["Application Tier"]
                API["HR API<br/>Pod: portal-hr-api<br/>Port: 3000"]
            end
            
            subgraph DataTier["Data Tier"]
                PG["PostgreSQL<br/>Pod: portal-postgres<br/>Port: 5432"]
            end
        end
        
        subgraph RDSZone["🔒 RDS Security Zone"]
            RDS["RDS PostgreSQL<br/>innovatech-hrdb-dev<br/>Port: 5432"]
        end
    end

    subgraph ServerlessZone["⚡ SERVERLESS ZONE"]
        Lambda["Lambda Function<br/>hr-onboard<br/>HTTPS Endpoint"]
    end

    %% Trust Boundary Crossings
    Internet -->|"❌ → ✅<br/>TLS Termination"| IGW
    IGW -->|"Port 80"| LB
    LB -->|"Trust Boundary 1"| Frontend
    Frontend -->|"Trust Boundary 2<br/>API Proxy"| API
    API -->|"Trust Boundary 3<br/>DB Connection"| PG
    API -.->|"Trust Boundary 4<br/>Future: AWS RDS"| RDS
    API -->|"Trust Boundary 5<br/>HTTPS"| Lambda
    
    EKSZone -->|"Outbound Only"| NAT
    NAT --> Internet

    %% Styling
    classDef untrusted fill:#ffcdd2,stroke:#c62828,color:#b71c1c
    classDef dmz fill:#fff9c4,stroke:#f9a825,color:#f57f17
    classDef trusted fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
    classDef serverless fill:#e1bee7,stroke:#7b1fa2,color:#4a148c
    classDef presentation fill:#bbdefb,stroke:#1976d2,color:#0d47a1
    classDef application fill:#b2dfdb,stroke:#00796b,color:#004d40
    classDef data fill:#ffccbc,stroke:#e64a19,color:#bf360c
    
    class Internet untrusted
    class IGW,LB,NAT dmz
    class Frontend presentation
    class API application
    class PG,RDS data
    class Lambda serverless
```

## Zero Trust Architecture Implementation

### Principle: "Never Trust, Always Verify"

```mermaid
flowchart LR
    subgraph ZeroTrust["Zero Trust Model"]
        Identity["🔐 Identity<br/>Verification"]
        Device["📱 Device<br/>Verification"]
        Network["🌐 Network<br/>Segmentation"]
        Data["📊 Data<br/>Protection"]
        Visibility["👁️ Visibility &<br/>Analytics"]
    end

    subgraph Implementation["Implementation in Innovatech"]
        RBAC["Kubernetes RBAC"]
        SG["Security Groups"]
        Secrets["K8s Secrets"]
        Logs["CloudWatch Logs"]
    end

    Identity --> RBAC
    Network --> SG
    Data --> Secrets
    Visibility --> Logs
```

## Trust Boundaries

### Trust Boundary Matrix

| Boundary | From Zone | To Zone | Control | Protocol | Port |
|----------|-----------|---------|---------|----------|------|
| TB-1 | Internet | DMZ | LoadBalancer SG | HTTP | 80 |
| TB-2 | DMZ | Presentation Tier | EKS Node SG | HTTP | 80 |
| TB-3 | Presentation Tier | Application Tier | K8s Network | HTTP | 3000 |
| TB-4 | Application Tier | Data Tier | K8s Network | TCP | 5432 |
| TB-5 | Application Tier | Serverless | Lambda URL Auth | HTTPS | 443 |
| TB-6 | EKS Nodes | RDS | RDS SG | TCP | 5432 |

### Trust Boundary Details

```mermaid
flowchart TB
    subgraph TB1["Trust Boundary 1: Internet → LoadBalancer"]
        direction LR
        TB1_From["🔴 Untrusted<br/>Internet"]
        TB1_Control["⚡ AWS ELB<br/>Security Group"]
        TB1_To["🟡 DMZ<br/>LoadBalancer"]
        TB1_From --> TB1_Control --> TB1_To
    end

    subgraph TB2["Trust Boundary 2: LoadBalancer → Frontend"]
        direction LR
        TB2_From["🟡 DMZ<br/>LoadBalancer"]
        TB2_Control["🛡️ EKS Node<br/>Security Group"]
        TB2_To["🔵 Presentation<br/>Nginx"]
        TB2_From --> TB2_Control --> TB2_To
    end

    subgraph TB3["Trust Boundary 3: Frontend → Backend"]
        direction LR
        TB3_From["🔵 Presentation<br/>Nginx"]
        TB3_Control["🔒 K8s Service<br/>ClusterIP"]
        TB3_To["🟢 Application<br/>HR API"]
        TB3_From --> TB3_Control --> TB3_To
    end

    subgraph TB4["Trust Boundary 4: Backend → Database"]
        direction LR
        TB4_From["🟢 Application<br/>HR API"]
        TB4_Control["🔒 K8s Service<br/>ClusterIP"]
        TB4_To["📊 Data<br/>PostgreSQL"]
        TB4_From --> TB4_Control --> TB4_To
    end

    subgraph TB5["Trust Boundary 5: Backend → Lambda"]
        direction LR
        TB5_From["🟢 Application<br/>HR API"]
        TB5_Control["🔐 HTTPS<br/>Lambda URL"]
        TB5_To["⚡ Serverless<br/>Lambda"]
        TB5_From --> TB5_Control --> TB5_To
    end
```

## Micro-segmentation Strategy

### Network Segmentation Layers

```mermaid
flowchart TB
    subgraph L1["Layer 1: VPC Segmentation"]
        VPC["VPC: 10.20.0.0/16"]
        PublicSN["Public Subnets<br/>10.20.1-3.0/24"]
        PrivateSN["Private Subnets<br/>10.20.11-13.0/24"]
        VPC --> PublicSN
        VPC --> PrivateSN
    end

    subgraph L2["Layer 2: Security Group Segmentation"]
        LBSG["LB Security Group<br/>Ingress: 80 from 0.0.0.0/0"]
        EKSSG["EKS Node SG<br/>Ingress: From LB, Control Plane"]
        RDSSG["RDS Security Group<br/>Ingress: 5432 from EKS SG"]
    end

    subgraph L3["Layer 3: Kubernetes Namespace Segmentation"]
        Portal["namespace: portal<br/>Application workloads"]
        KubeSystem["namespace: kube-system<br/>System components"]
    end

    subgraph L4["Layer 4: Service-Level Segmentation"]
        FrontendSvc["portal-frontend-svc<br/>Type: LoadBalancer"]
        APISvc["portal-hr-api-svc<br/>Type: ClusterIP"]
        DBSvc["portal-postgres<br/>Type: ClusterIP"]
    end

    L1 --> L2 --> L3 --> L4
```

### Micro-segmentation Controls

| Layer | Mechanism | Implementation |
|-------|-----------|----------------|
| Network | VPC Subnets | Public/Private subnet separation |
| Security Group | AWS SG | Service-specific ingress rules |
| Namespace | K8s Namespace | Workload isolation per application |
| Service | K8s Service Type | ClusterIP for internal, LoadBalancer for external |
| Pod | K8s Network Policies | (Future: Calico/Cilium) |

## Least Privilege Implementation

### Security Group Rules (Least Privilege)

```mermaid
flowchart LR
    subgraph LBSG["LoadBalancer SG"]
        LBIn["Ingress: 80/TCP<br/>Source: 0.0.0.0/0"]
        LBOut["Egress: All<br/>Dest: VPC"]
    end

    subgraph EKSSG["EKS Node SG"]
        EKSIn1["Ingress: 443/TCP<br/>Source: Control Plane"]
        EKSIn2["Ingress: 10250/TCP<br/>Source: Control Plane"]
        EKSIn3["Ingress: All<br/>Source: Self"]
        EKSOut["Egress: All<br/>Dest: 0.0.0.0/0"]
    end

    subgraph RDSSG["RDS SG"]
        RDSIn["Ingress: 5432/TCP<br/>Source: EKS Node SG"]
        RDSOut["Egress: All<br/>Dest: 0.0.0.0/0"]
    end

    LBSG --> EKSSG --> RDSSG
```

### Kubernetes RBAC (Least Privilege)

| Role | Scope | Permissions | Reference |
|------|-------|-------------|-----------|
| cluster-admin | Cluster | Full access | `k8s/rbac/cluster-admin-rbac.yaml` |
| portal-developer | portal namespace | CRUD on pods, services, configmaps, secrets, deployments | `k8s/rbac/portal-developer-rbac.yaml` |

## Security Zone Access Control Matrix

| Source Zone | Destination Zone | Allowed | Port(s) | Protocol | Control |
|-------------|------------------|---------|---------|----------|---------|
| Internet | DMZ | ✅ | 80 | HTTP | LB Security Group |
| DMZ | Presentation Tier | ✅ | 80 | HTTP | EKS Node SG |
| Presentation Tier | Application Tier | ✅ | 3000 | HTTP | K8s Service |
| Application Tier | Data Tier | ✅ | 5432 | TCP | K8s Service |
| Application Tier | Serverless | ✅ | 443 | HTTPS | Lambda URL |
| EKS Nodes | RDS | ✅ | 5432 | TCP | RDS SG |
| Internet | Application Tier | ❌ | - | - | No direct access |
| Internet | Data Tier | ❌ | - | - | No direct access |
| DMZ | Data Tier | ❌ | - | - | No direct access |

## Requirements Compliance

### REQ-NCA-P3-06: Zero Trust Architecture

| Principle | Implementation | Status |
|-----------|----------------|--------|
| Verify explicitly | AWS Security Groups, K8s RBAC | ✅ |
| Use least privilege access | Minimal port exposure, role-based access | ✅ |
| Assume breach | Network segmentation, isolated tiers | ✅ |

### REQ-NCA-P3-07: Micro-segmentation

| Strategy | Implementation | Status |
|----------|----------------|--------|
| Network segmentation | VPC public/private subnets | ✅ |
| Security group isolation | Per-service security groups | ✅ |
| Namespace isolation | portal namespace for app workloads | ✅ |
| Service isolation | ClusterIP for internal services | ✅ |

### REQ-NCA-P3-08: Least Privilege Firewall Rules

| Rule | Implementation | Status |
|------|----------------|--------|
| Minimal ingress | Only required ports (80, 443, 5432) | ✅ |
| Source restriction | Security group references, not CIDRs | ✅ |
| Service-specific rules | Separate SG per tier | ✅ |

## Related Documentation

- [Network Diagram](./network-diagram.md)
- [Data Flow Diagram](./data-flow.md)
- [Kubernetes Network](./kubernetes-network.md)
- [Network Architecture Document](./NETWORK.md)
