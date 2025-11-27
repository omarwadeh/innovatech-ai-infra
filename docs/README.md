# Innovatech AI Infrastructure Documentation

Welcome to the documentation for the Innovatech AI Infrastructure project. This documentation covers the network architecture, security design, and operational aspects of the infrastructure.

## Architecture Documentation

Comprehensive architecture documentation is available in the [`docs/architecture/`](./architecture/) directory:

| Document | Description |
|----------|-------------|
| [Network Diagram](./architecture/network-diagram.md) | AWS VPC network architecture diagram with CIDR blocks, subnets, and component connectivity |
| [Security Zones](./architecture/security-zones.md) | Zero Trust boundaries, micro-segmentation strategy, and trust boundary definitions |
| [Data Flow Diagram](./architecture/data-flow.md) | Employee onboarding/offboarding flows and API request flows |
| [Kubernetes Network](./architecture/kubernetes-network.md) | Kubernetes cluster networking, services, pods, and DNS configuration |
| [Network Architecture (NETWORK.md)](./architecture/NETWORK.md) | Comprehensive network documentation including VPC design, security groups, and HA design |

## Quick Links

### Infrastructure Components

| Component | Location | Description |
|-----------|----------|-------------|
| VPC Module | [`infrastructure/modules/vpc/`](../infrastructure/modules/vpc/) | VPC, subnets, NAT Gateway |
| EKS Module | [`infrastructure/modules/eks/`](../infrastructure/modules/eks/) | EKS cluster configuration |
| RDS Module | [`infrastructure/modules/rds/`](../infrastructure/modules/rds/) | PostgreSQL RDS instance |
| Dev Environment | [`infrastructure/envs/dev/`](../infrastructure/envs/dev/) | Development environment configuration |

### Kubernetes Resources

| Resource | Location | Description |
|----------|----------|-------------|
| Portal Namespace | [`k8s/portal/`](../k8s/portal/) | Application workloads |
| RBAC Configuration | [`k8s/rbac/`](../k8s/rbac/) | Role-based access control |

### Applications

| Application | Location | Description |
|-------------|----------|-------------|
| HR API | [`app/hr-api/`](../app/hr-api/) | Node.js backend API |
| Portal Frontend | [`app/portal-frontend/`](../app/portal-frontend/) | Nginx-served frontend |

## Requirements Compliance

This infrastructure implements the following requirements:

| Requirement | Description | Status |
|-------------|-------------|--------|
| REQ-NCA-P3-06 | Zero Trust Architecture | ✅ Implemented |
| REQ-NCA-P3-07 | Micro-segmentation | ✅ Implemented |
| REQ-NCA-P3-08 | Least Privilege Firewall Rules | ✅ Implemented |

For detailed compliance information, see the [Network Architecture Document](./architecture/NETWORK.md#requirements-compliance).

## Getting Started

### Prerequisites

- AWS CLI configured with appropriate credentials
- Terraform >= 1.0
- kubectl configured for EKS access
- Docker for building application images

### Deploying Infrastructure

```bash
cd infrastructure/envs/dev
terraform init
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
```

### Deploying Applications

```bash
# Configure kubectl for EKS
aws eks update-kubeconfig --name innovatech-dev-eks --region eu-west-1

# Deploy Kubernetes resources
kubectl apply -f k8s/portal/
kubectl apply -f k8s/rbac/
```

## Contributing

Please ensure all infrastructure changes:
1. Follow the existing naming conventions
2. Maintain security group least privilege principles
3. Update relevant documentation
4. Pass Terraform plan validation
