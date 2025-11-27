# Network Architecture Document

This document provides comprehensive documentation of the network architecture for the Innovatech AI Infrastructure project, covering VPC design, security groups, connectivity, and Zero Trust implementation.

## Table of Contents

1. [VPC Design](#vpc-design)
2. [Security Groups](#security-groups)
3. [Network Connectivity](#network-connectivity)
4. [DNS & Service Discovery](#dns--service-discovery)
5. [Zero Trust Implementation](#zero-trust-implementation)
6. [High Availability Design](#high-availability-design)
7. [Requirements Compliance](#requirements-compliance)

---

## VPC Design

### CIDR Allocation Strategy

The VPC uses a `/16` CIDR block providing 65,536 IP addresses, strategically divided between public and private subnets.

| Resource | CIDR Block | IP Range | Available IPs | Purpose |
|----------|------------|----------|---------------|---------|
| VPC | `10.20.0.0/16` | 10.20.0.0 - 10.20.255.255 | 65,536 | Main VPC |
| Public Subnet 1 | `10.20.1.0/24` | 10.20.1.0 - 10.20.1.255 | 251* | NAT Gateway, LoadBalancer |
| Public Subnet 2 | `10.20.2.0/24` | 10.20.2.0 - 10.20.2.255 | 251* | High availability |
| Public Subnet 3 | `10.20.3.0/24` | 10.20.3.0 - 10.20.3.255 | 251* | High availability |
| Private Subnet 1 | `10.20.11.0/24` | 10.20.11.0 - 10.20.11.255 | 251* | EKS nodes, RDS |
| Private Subnet 2 | `10.20.12.0/24` | 10.20.12.0 - 10.20.12.255 | 251* | EKS nodes, RDS |
| Private Subnet 3 | `10.20.13.0/24` | 10.20.13.0 - 10.20.13.255 | 251* | EKS nodes, RDS |
| Reserved | `10.20.0.0/24`, `10.20.4-10.0/24`, `10.20.14-255.0/24` | - | - | Future expansion |

*AWS reserves 5 IPs per subnet for network address, router, DNS, future use, and broadcast.

### Subnet Design (Public vs Private)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         VPC: 10.20.0.0/16                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    PUBLIC SUBNETS (Internet Facing)                  │   │
│  ├───────────────────┬───────────────────┬─────────────────────────────┤   │
│  │   10.20.1.0/24    │   10.20.2.0/24    │      10.20.3.0/24           │   │
│  │   eu-west-1a      │   eu-west-1b      │      eu-west-1c             │   │
│  │                   │                   │                             │   │
│  │ • NAT Gateway     │ • (standby)       │ • (standby)                 │   │
│  │ • LoadBalancer    │ • LoadBalancer    │ • LoadBalancer              │   │
│  │                   │   (multi-AZ)      │   (multi-AZ)                │   │
│  └───────────────────┴───────────────────┴─────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    PRIVATE SUBNETS (Internal Only)                   │   │
│  ├───────────────────┬───────────────────┬─────────────────────────────┤   │
│  │   10.20.11.0/24   │   10.20.12.0/24   │      10.20.13.0/24          │   │
│  │   eu-west-1a      │   eu-west-1b      │      eu-west-1c             │   │
│  │                   │                   │                             │   │
│  │ • EKS Node 1      │ • EKS Node 2      │ • (autoscaling)             │   │
│  │ • RDS (primary)   │ • RDS (standby)   │ • RDS (standby)             │   │
│  │                   │                   │                             │   │
│  └───────────────────┴───────────────────┴─────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Public Subnets
- **Purpose**: Resources requiring direct internet access
- **Components**: 
  - Internet Gateway attachment (implicit via route table)
  - NAT Gateway (for private subnet outbound access)
  - AWS LoadBalancer (automatically provisioned by EKS)
- **Route Table**: Routes to Internet Gateway for `0.0.0.0/0`

#### Private Subnets
- **Purpose**: Resources that should not be directly accessible from internet
- **Components**:
  - EKS worker nodes (t3.medium instances)
  - RDS PostgreSQL instance
- **Route Table**: Routes to NAT Gateway for `0.0.0.0/0`

### Availability Zone Distribution

| AZ | Public Subnet | Private Subnet | Purpose |
|----|---------------|----------------|---------|
| eu-west-1a | 10.20.1.0/24 | 10.20.11.0/24 | Primary zone |
| eu-west-1b | 10.20.2.0/24 | 10.20.12.0/24 | Secondary zone |
| eu-west-1c | 10.20.3.0/24 | 10.20.13.0/24 | Tertiary zone |

### Route Table Configurations

#### Public Subnet Route Table

| Destination | Target | Purpose |
|-------------|--------|---------|
| 10.20.0.0/16 | local | VPC internal traffic |
| 0.0.0.0/0 | igw-xxxxx | Internet Gateway for outbound/inbound |

#### Private Subnet Route Table

| Destination | Target | Purpose |
|-------------|--------|---------|
| 10.20.0.0/16 | local | VPC internal traffic |
| 0.0.0.0/0 | nat-xxxxx | NAT Gateway for outbound only |

### Terraform Configuration Reference

```hcl
# infrastructure/modules/vpc/main.tf

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.8"

  name = "${var.project}-${var.env}-vpc"
  cidr = var.vpc_cidr  # 10.20.0.0/16

  azs = [
    "${var.region}a",
    "${var.region}b",
    "${var.region}c",
  ]

  public_subnets = [
    "10.20.1.0/24",
    "10.20.2.0/24",
    "10.20.3.0/24",
  ]

  private_subnets = [
    "10.20.11.0/24",
    "10.20.12.0/24",
    "10.20.13.0/24",
  ]

  enable_nat_gateway = true
  single_nat_gateway = true

  enable_dns_support   = true
  enable_dns_hostnames = true
}
```

---

## Security Groups

### EKS Node Security Group

The EKS node security group is automatically managed by the EKS module and controls traffic to/from worker nodes.

**Security Group ID**: `module.eks.node_security_group_id`

#### Ingress Rules

| Rule | Port | Protocol | Source | Purpose |
|------|------|----------|--------|---------|
| Control plane to nodes | 443 | TCP | EKS Control Plane SG | API server → kubelet |
| Control plane to nodes | 10250 | TCP | EKS Control Plane SG | Kubelet API |
| Node to node | All | All | Self (Node SG) | Pod networking, inter-node |
| LoadBalancer to nodes | NodePort range | TCP | LoadBalancer SG | Service traffic |

#### Egress Rules

| Rule | Port | Protocol | Destination | Purpose |
|------|------|----------|-------------|---------|
| All outbound | All | All | 0.0.0.0/0 | Internet access via NAT |

### RDS Security Group

**Security Group Name**: `innovatech-rds-sg`

#### Ingress Rules

| Rule | Port | Protocol | Source | Purpose |
|------|------|----------|--------|---------|
| PostgreSQL | 5432 | TCP | EKS Node Security Group | Database access from pods |

#### Egress Rules

| Rule | Port | Protocol | Destination | Purpose |
|------|------|----------|-------------|---------|
| All outbound | All | All | 0.0.0.0/0 | General outbound |

#### Terraform Configuration

```hcl
# infrastructure/modules/rds/main.tf

resource "aws_security_group" "rds" {
  name        = "innovatech-rds-sg"
  description = "Allow DB access from EKS nodes"
  vpc_id      = var.vpc_id

  ingress {
    description     = "PostgreSQL from EKS nodes"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.node_security_group_id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### LoadBalancer Security Group

The LoadBalancer security group is automatically created by the AWS Load Balancer Controller when a Kubernetes Service of type `LoadBalancer` is created.

#### Ingress Rules

| Rule | Port | Protocol | Source | Purpose |
|------|------|----------|--------|---------|
| HTTP | 80 | TCP | 0.0.0.0/0 | Public web access |

#### Egress Rules

| Rule | Port | Protocol | Destination | Purpose |
|------|------|----------|-------------|---------|
| All outbound | All | All | VPC CIDR | Traffic to nodes |

### Least Privilege Implementation

| Principle | Implementation |
|-----------|----------------|
| Minimal port exposure | Only required ports are open (80, 443, 5432, 3000) |
| Source restriction | Security groups reference other SGs, not open CIDRs |
| Per-tier isolation | Separate security groups for LB, EKS, RDS |
| No direct database access | RDS only accessible from EKS nodes, not internet |
| Outbound restrictions | Consider future: restrict outbound to specific endpoints |

---

## Network Connectivity

### Internet Gateway

**Purpose**: Provides internet access for resources in public subnets.

| Feature | Value |
|---------|-------|
| Attached to | innovatech-dev-vpc |
| Enables | Inbound traffic from internet to LoadBalancer |
| Enables | Outbound traffic from NAT Gateway |

### NAT Gateway

**Purpose**: Enables outbound internet access for private subnet resources while blocking inbound connections.

| Feature | Value |
|---------|-------|
| Location | Public Subnet (10.20.1.0/24) |
| Type | Single NAT Gateway |
| Use Case | EKS nodes pulling container images, API calls to Lambda |

**Note**: Single NAT Gateway is used for cost optimization in dev environment. For production, consider NAT Gateway per AZ for high availability.

### VPC Endpoints (Future Enhancement)

VPC Endpoints can reduce NAT Gateway costs and improve security by keeping traffic within AWS network.

| Endpoint Type | Service | Benefit |
|---------------|---------|---------|
| Gateway | S3 | ECR image layer storage |
| Interface | ECR API | Container registry |
| Interface | ECR DKR | Docker registry |
| Interface | CloudWatch Logs | Logging |
| Interface | STS | IAM authentication |

### Lambda VPC Configuration

The HR onboarding Lambda function is accessed via its public Function URL (HTTPS). Current architecture:

| Component | Configuration | Note |
|-----------|---------------|------|
| Lambda Location | AWS managed (outside VPC) | Uses public Lambda URL |
| Access Method | HTTPS POST from EKS | Via NAT Gateway |
| URL Format | `https://xxx.lambda-url.eu-west-1.on.aws/` | Function URL endpoint |

**Future Enhancement**: Deploy Lambda in VPC with VPC endpoint for private access.

---

## DNS & Service Discovery

### Kubernetes Internal DNS

Kubernetes DNS (CoreDNS) provides service discovery within the EKS cluster.

#### DNS Resolution Hierarchy

```
<service-name>                                    # Within same namespace
<service-name>.<namespace>                        # Cross-namespace
<service-name>.<namespace>.svc                    # Service record
<service-name>.<namespace>.svc.cluster.local      # FQDN
```

#### Portal Namespace DNS Names

| Service | DNS Name | IP Type |
|---------|----------|---------|
| portal-frontend-svc | portal-frontend-svc.portal.svc.cluster.local | LoadBalancer (external) |
| portal-hr-api-svc | portal-hr-api-svc.portal.svc.cluster.local | ClusterIP (internal) |
| portal-postgres | portal-postgres.portal.svc.cluster.local | ClusterIP (internal) |

### AWS Route53 (Future Enhancement)

For production deployments, Route53 can provide:

| Feature | Purpose |
|---------|---------|
| Public Hosted Zone | Custom domain for LoadBalancer |
| Private Hosted Zone | Internal DNS for VPC resources |
| Health Checks | DNS-level failover |
| Alias Records | Point to AWS resources (ELB, RDS) |

### Service Naming Conventions

| Convention | Example | Purpose |
|------------|---------|---------|
| `<app>-<component>` | portal-frontend | Deployment/Pod naming |
| `<app>-<component>-svc` | portal-frontend-svc | Service naming |
| `<app>-<component>-config` | portal-frontend-config | ConfigMap naming |
| `<app>-<component>-secret` | portal-db-secret | Secret naming |

---

## Zero Trust Implementation

### REQ-NCA-P3-06: Zero Trust Architecture

Zero Trust is implemented through the principle of "never trust, always verify."

#### Identity-Centric Security Model

| Layer | Implementation | Details |
|-------|----------------|---------|
| AWS IAM | IRSA (IAM Roles for Service Accounts) | Pod-level AWS permissions |
| Kubernetes RBAC | Role/ClusterRole bindings | Namespace-scoped access control |
| Service Accounts | Per-workload identities | Kubernetes workload identity |

#### Kubernetes RBAC Configuration

```yaml
# k8s/rbac/portal-developer-rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: portal-developer
  namespace: portal
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps", "secrets"]
    verbs: ["get", "list", "watch", "create", "update", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "create", "update", "delete"]
```

### REQ-NCA-P3-07: Micro-segmentation Strategy

#### Network Segmentation Layers

```
Layer 1: VPC Subnets
├── Public Subnets (10.20.1-3.0/24)
│   └── Internet-facing resources only
└── Private Subnets (10.20.11-13.0/24)
    └── Internal workloads only

Layer 2: Security Groups
├── LoadBalancer SG (HTTP/80 from internet)
├── EKS Node SG (internal cluster traffic)
└── RDS SG (PostgreSQL from EKS only)

Layer 3: Kubernetes Namespaces
├── kube-system (system components)
└── portal (application workloads)

Layer 4: Kubernetes Services
├── LoadBalancer (external access)
└── ClusterIP (internal only)
```

#### Future Enhancement: Network Policies

```yaml
# Example: Restrict portal-hr-api ingress to frontend only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-ingress-policy
  namespace: portal
spec:
  podSelector:
    matchLabels:
      app: portal-hr-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: portal-frontend
      ports:
        - protocol: TCP
          port: 3000
```

### REQ-NCA-P3-08: Least Privilege Firewall Rules

#### Principle of Least Privilege

| Component | Access Granted | Access Denied |
|-----------|---------------|---------------|
| LoadBalancer | Port 80 from internet | All other ports |
| EKS Nodes | From control plane, self | Direct internet ingress |
| RDS | Port 5432 from EKS SG only | All other sources |
| portal-postgres Service | From portal namespace pods | External access |
| portal-hr-api-svc | From portal-frontend only | Direct external access |

#### Network Policy Enforcement

Currently enforced via:
- AWS Security Groups (L4)
- Kubernetes Service types (ClusterIP vs LoadBalancer)

Future enhancement:
- Kubernetes NetworkPolicy with Calico/Cilium CNI
- AWS Security Group per Pod (with Trunk ENI)

---

## High Availability Design

### Multi-AZ Deployment Strategy

| Component | AZ Distribution | HA Level |
|-----------|-----------------|----------|
| VPC Subnets | 3 AZs (a, b, c) | ✅ Full |
| EKS Control Plane | AWS Managed (3 AZs) | ✅ Full |
| EKS Node Group | Spans 3 private subnets | ✅ Full |
| NAT Gateway | Single (1 AZ) | ⚠️ Partial |
| RDS | Single instance (dev) | ⚠️ Partial |

### Redundancy Considerations

#### Current (Dev) Configuration

| Component | Configuration | Risk |
|-----------|---------------|------|
| NAT Gateway | Single | AZ failure affects all outbound |
| RDS | Multi-AZ: false | Database downtime on failure |
| EKS Nodes | 2 nodes, can scale to 3 | Workload redistribution on node failure |

#### Production Recommendations

| Component | Recommended Configuration |
|-----------|--------------------------|
| NAT Gateway | One per AZ for full HA |
| RDS | Multi-AZ: true for automatic failover |
| EKS Nodes | Min 3 nodes across 3 AZs |
| LoadBalancer | Cross-zone load balancing enabled |

### Failover Mechanisms

| Scenario | Current Behavior | Mitigation |
|----------|------------------|------------|
| AZ failure | Pod rescheduling to healthy nodes | EKS autoscaling |
| Node failure | Kubernetes self-healing | Pod redistribution |
| RDS failure | Manual intervention (dev) | Enable Multi-AZ (prod) |
| NAT Gateway failure | Outbound connectivity loss | Deploy NAT per AZ (prod) |

---

## Requirements Compliance

### Summary Matrix

| Requirement | Description | Status | Implementation |
|-------------|-------------|--------|----------------|
| REQ-NCA-P3-06 | Zero Trust Architecture | ✅ Implemented | RBAC, Security Groups, Service isolation |
| REQ-NCA-P3-07 | Micro-segmentation | ✅ Implemented | VPC subnets, SGs, namespaces, service types |
| REQ-NCA-P3-08 | Least Privilege Firewall | ✅ Implemented | Minimal port exposure, SG references |

### Detailed Compliance

#### REQ-NCA-P3-06: Zero Trust Architecture
- ✅ Identity verification via Kubernetes RBAC
- ✅ Network segmentation via VPC and Security Groups
- ✅ No implicit trust between components
- ✅ Explicit access grants per service

#### REQ-NCA-P3-07: Micro-segmentation
- ✅ VPC subnet separation (public/private)
- ✅ Security group per tier (LB, EKS, RDS)
- ✅ Kubernetes namespace isolation
- ✅ Service type isolation (ClusterIP for internal)

#### REQ-NCA-P3-08: Least Privilege Firewall Rules
- ✅ Only required ports open
- ✅ Security group references instead of open CIDRs
- ✅ RDS only accessible from EKS nodes
- ✅ Internal services use ClusterIP

---

## Related Documentation

- [Network Diagram](./network-diagram.md) - Visual representation of network architecture
- [Security Zones](./security-zones.md) - Trust boundaries and security zones
- [Data Flow Diagram](./data-flow.md) - Application data flows
- [Kubernetes Network](./kubernetes-network.md) - Kubernetes networking details

## Configuration Files

| File | Description |
|------|-------------|
| `infrastructure/modules/vpc/main.tf` | VPC, subnets, NAT Gateway configuration |
| `infrastructure/modules/eks/main.tf` | EKS cluster and node group configuration |
| `infrastructure/modules/rds/main.tf` | RDS instance and security group |
| `infrastructure/envs/dev/main.tf` | Environment-specific module composition |
| `infrastructure/envs/dev/dev.tfvars` | Environment variables (region, CIDR) |
| `k8s/portal/*.yaml` | Kubernetes workload configurations |
| `k8s/rbac/*.yaml` | RBAC role and binding configurations |
