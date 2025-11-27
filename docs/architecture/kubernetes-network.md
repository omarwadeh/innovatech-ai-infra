# Kubernetes Network Diagram

This document provides a detailed view of the Kubernetes networking within the Innovatech AI Infrastructure EKS cluster.

## Kubernetes Cluster Network Overview

```mermaid
flowchart TB
    subgraph AWS["☁️ AWS Cloud"]
        subgraph VPC["VPC: 10.20.0.0/16"]
            subgraph PublicSubnet["Public Subnets"]
                LB["⚖️ LoadBalancer<br/>AWS ELB<br/>External IP: auto-assigned"]
            end
            
            subgraph PrivateSubnets["Private Subnets"]
                subgraph EKS["🎯 EKS Cluster: innovatech-dev-eks"]
                    subgraph NodeGroup["Managed Node Group"]
                        Node1["🖥️ EKS Node 1<br/>t3.medium"]
                        Node2["🖥️ EKS Node 2<br/>t3.medium"]
                    end
                    
                    subgraph KubeSystem["namespace: kube-system"]
                        CoreDNS["📡 CoreDNS<br/>Cluster DNS"]
                        KubeProxy["🔄 kube-proxy<br/>Network Rules"]
                        AWSCNI["🔌 AWS VPC CNI<br/>Pod Networking"]
                    end
                    
                    subgraph Portal["namespace: portal"]
                        subgraph FrontendDeploy["Deployment: portal-frontend"]
                            FrontendPod["📱 Pod: portal-frontend<br/>nginx:1.27-alpine<br/>Container Port: 80"]
                        end
                        
                        subgraph APIDeploy["Deployment: portal-hr-api"]
                            APIPod["🔧 Pod: portal-hr-api<br/>portal-hr-api:v2<br/>Container Port: 3000"]
                        end
                        
                        subgraph DBDeploy["Deployment: portal-postgres"]
                            DBPod["🗄️ Pod: portal-postgres<br/>postgres:15-alpine<br/>Container Port: 5432"]
                        end
                        
                        FrontendSvc["🔗 Service: portal-frontend-svc<br/>Type: LoadBalancer<br/>Port: 80 → 80"]
                        APISvc["🔗 Service: portal-hr-api-svc<br/>Type: ClusterIP<br/>Port: 3000 → 3000"]
                        DBSvc["🔗 Service: portal-postgres<br/>Type: ClusterIP<br/>Port: 5432 → 5432"]
                        
                        ConfigMap["📄 ConfigMap: portal-frontend-config<br/>• index.html<br/>• styles.css<br/>• script.js<br/>• nginx.conf"]
                        Secret["🔐 Secret: portal-db-secret<br/>• DB_HOST<br/>• DB_PORT<br/>• DB_NAME<br/>• DB_USER<br/>• DB_PASSWORD"]
                    end
                end
            end
        end
    end

    %% External connections
    LB -->|"Port 80"| FrontendSvc
    
    %% Service to Pod connections
    FrontendSvc --> FrontendPod
    APISvc --> APIPod
    DBSvc --> DBPod
    
    %% Pod to Service connections
    FrontendPod -->|"/api/* proxy"| APISvc
    APIPod --> DBSvc
    
    %% ConfigMap and Secret mounts
    ConfigMap -.->|"volume mount"| FrontendPod
    Secret -.->|"envFrom"| APIPod
    Secret -.->|"env"| DBPod
    
    %% CoreDNS provides DNS
    CoreDNS -.->|"DNS resolution"| FrontendPod
    CoreDNS -.->|"DNS resolution"| APIPod
    
    classDef service fill:#e8f5e9,stroke:#388e3c
    classDef pod fill:#e3f2fd,stroke:#1976d2
    classDef config fill:#fff3e0,stroke:#f57c00
    classDef secret fill:#fce4ec,stroke:#c2185b
    classDef system fill:#f5f5f5,stroke:#616161
    
    class FrontendSvc,APISvc,DBSvc service
    class FrontendPod,APIPod,DBPod pod
    class ConfigMap config
    class Secret secret
    class CoreDNS,KubeProxy,AWSCNI system
```

## Namespace: portal

### Services

```mermaid
flowchart LR
    subgraph External["External Access"]
        Internet["🌐 Internet"]
        LB["⚖️ AWS LoadBalancer"]
    end

    subgraph PortalNS["namespace: portal"]
        subgraph Services["Kubernetes Services"]
            FrontendSvc["portal-frontend-svc<br/>Type: LoadBalancer<br/>Port: 80"]
            APISvc["portal-hr-api-svc<br/>Type: ClusterIP<br/>Port: 3000"]
            DBSvc["portal-postgres<br/>Type: ClusterIP<br/>Port: 5432"]
        end
        
        subgraph Pods["Pods"]
            Frontend["portal-frontend<br/>Port: 80"]
            API["portal-hr-api<br/>Port: 3000"]
            DB["portal-postgres<br/>Port: 5432"]
        end
    end

    Internet --> LB
    LB --> FrontendSvc
    FrontendSvc --> Frontend
    Frontend -->|"Nginx proxy"| APISvc
    APISvc --> API
    API --> DBSvc
    DBSvc --> DB

    classDef lb fill:#bbdefb,stroke:#1976d2
    classDef clusterip fill:#c8e6c9,stroke:#388e3c
    classDef pod fill:#fff3e0,stroke:#f57c00
    
    class FrontendSvc lb
    class APISvc,DBSvc clusterip
    class Frontend,API,DB pod
```

### Service Details

| Service Name | Type | Port | Target Port | Selector | DNS Name |
|--------------|------|------|-------------|----------|----------|
| portal-frontend-svc | LoadBalancer | 80 | 80 | `app: portal-frontend` | `portal-frontend-svc.portal.svc.cluster.local` |
| portal-hr-api-svc | ClusterIP | 3000 | 3000 | `app: portal-hr-api` | `portal-hr-api-svc.portal.svc.cluster.local` |
| portal-postgres | ClusterIP | 5432 | 5432 | `app: portal-postgres` | `portal-postgres.portal.svc.cluster.local` |

## Pod Communication

```mermaid
flowchart TB
    subgraph PortalNS["namespace: portal"]
        subgraph FrontendPod["Pod: portal-frontend"]
            NginxContainer["Container: nginx<br/>Image: nginx:1.27-alpine<br/>Port: 80"]
            NginxVol1["Volume: portal-frontend-files<br/>Mount: /usr/share/nginx/html"]
            NginxVol2["Volume: portal-nginx-conf<br/>Mount: /etc/nginx/nginx.conf"]
        end
        
        subgraph APIPod["Pod: portal-hr-api"]
            APIContainer["Container: hr-api<br/>Image: portal-hr-api:v2<br/>Port: 3000"]
            APIEnv["Environment:<br/>• DB_HOST: portal-postgres<br/>• DB_PORT: 5432<br/>• DB_NAME: hrdb<br/>• NODE_ENV: production<br/>• AWS_REGION: eu-west-1<br/>• LAMBDA_ONBOARD_URL: ..."]
        end
        
        subgraph DBPod["Pod: portal-postgres"]
            DBContainer["Container: postgres<br/>Image: postgres:15-alpine<br/>Port: 5432"]
            DBVol["Volume: data<br/>Mount: /var/lib/postgresql/data<br/>Type: emptyDir"]
            DBEnv["Environment:<br/>• POSTGRES_DB<br/>• POSTGRES_USER<br/>• POSTGRES_PASSWORD"]
        end
    end

    NginxContainer -->|"proxy_pass http://portal-hr-api-svc:3000/"| APIContainer
    APIContainer -->|"pg.Pool connection"| DBContainer

    NginxVol1 -.-> NginxContainer
    NginxVol2 -.-> NginxContainer
    APIEnv -.-> APIContainer
    DBVol -.-> DBContainer
    DBEnv -.-> DBContainer
```

## ConfigMaps and Secrets

```mermaid
flowchart LR
    subgraph Resources["Kubernetes Resources"]
        CM["📄 ConfigMap<br/>portal-frontend-config"]
        Secret["🔐 Secret<br/>portal-db-secret"]
    end

    subgraph CMData["ConfigMap Data"]
        HTML["index.html"]
        CSS["styles.css"]
        JS["script.js"]
        NginxConf["nginx.conf"]
    end

    subgraph SecretData["Secret Data (base64)"]
        DBHost["DB_HOST: portal-postgres"]
        DBPort["DB_PORT: 5432"]
        DBName["DB_NAME: hrdb"]
        DBUser["DB_USER: innovatech_admin"]
        DBPass["DB_PASSWORD: ****"]
    end

    subgraph Pods["Pods"]
        Frontend["portal-frontend"]
        API["portal-hr-api"]
        DB["portal-postgres"]
    end

    CM --> CMData
    Secret --> SecretData

    HTML -->|"volumeMount"| Frontend
    CSS -->|"volumeMount"| Frontend
    JS -->|"volumeMount"| Frontend
    NginxConf -->|"volumeMount"| Frontend

    DBHost -->|"envFrom"| API
    DBPort -->|"envFrom"| API
    DBName -->|"envFrom"| API
    DBUser -->|"envFrom"| API
    DBPass -->|"envFrom"| API

    DBName -->|"env"| DB
    DBUser -->|"env"| DB
    DBPass -->|"env"| DB
```

## Ingress/Egress Rules

### Current Implementation

The portal namespace currently uses Kubernetes Services for network isolation. ClusterIP services are only accessible within the cluster.

```mermaid
flowchart TB
    subgraph Ingress["Ingress Rules"]
        Ext["External Traffic<br/>(LoadBalancer)"]
        Int["Internal Traffic<br/>(ClusterIP)"]
    end

    subgraph PortalNS["namespace: portal"]
        Frontend["portal-frontend"]
        API["portal-hr-api"]
        DB["portal-postgres"]
    end

    subgraph Egress["Egress Rules"]
        Internet["Internet<br/>(via NAT Gateway)"]
        Lambda["Lambda URL<br/>(HTTPS)"]
    end

    Ext -->|"✅ Port 80"| Frontend
    Int -->|"✅ Port 3000"| API
    Int -->|"✅ Port 5432"| DB
    
    API -->|"✅ HTTPS"| Lambda
    API -->|"✅ via NAT"| Internet
```

### Network Policy (Future Enhancement)

```yaml
# Example NetworkPolicy for micro-segmentation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: portal-hr-api-policy
  namespace: portal
spec:
  podSelector:
    matchLabels:
      app: portal-hr-api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: portal-frontend
      ports:
        - protocol: TCP
          port: 3000
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: portal-postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
```

## DNS and Service Discovery

### Kubernetes DNS Resolution

```mermaid
flowchart LR
    subgraph CoreDNS["CoreDNS (kube-system)"]
        DNS["📡 CoreDNS<br/>Cluster DNS Server"]
    end

    subgraph Portal["namespace: portal"]
        API["portal-hr-api Pod"]
    end

    subgraph Resolution["DNS Resolution"]
        Short["portal-postgres"]
        Medium["portal-postgres.portal"]
        Long["portal-postgres.portal.svc"]
        FQDN["portal-postgres.portal.svc.cluster.local"]
    end

    subgraph Target["Target"]
        DBService["portal-postgres Service<br/>ClusterIP"]
    end

    API -->|"DNS Query"| DNS
    DNS --> Short
    DNS --> Medium
    DNS --> Long
    DNS --> FQDN
    Short --> Target
    Medium --> Target
    Long --> Target
    FQDN --> Target
```

### Service DNS Names

| Service | Short Name | FQDN |
|---------|-----------|------|
| portal-frontend-svc | `portal-frontend-svc` | `portal-frontend-svc.portal.svc.cluster.local` |
| portal-hr-api-svc | `portal-hr-api-svc` | `portal-hr-api-svc.portal.svc.cluster.local` |
| portal-postgres | `portal-postgres` | `portal-postgres.portal.svc.cluster.local` |

## Health Checks

```mermaid
flowchart TB
    subgraph APIHealthChecks["portal-hr-api Health Checks"]
        Readiness["Readiness Probe<br/>GET /health<br/>Port: 3000<br/>Initial: 5s<br/>Period: 10s"]
        Liveness["Liveness Probe<br/>GET /health<br/>Port: 3000<br/>Initial: 10s<br/>Period: 20s"]
    end

    subgraph HealthEndpoint["Health Endpoint"]
        Handler["GET /health"]
        DBCheck["Database Check<br/>SELECT 1 AS ok"]
    end

    subgraph Responses["Responses"]
        OK["200 OK<br/>{status: ok, db: up}"]
        Error["500 Error<br/>{status: error, db: down}"]
    end

    Readiness --> Handler
    Liveness --> Handler
    Handler --> DBCheck
    DBCheck -->|"Success"| OK
    DBCheck -->|"Failure"| Error
```

## Resource Configuration Reference

| Resource | File | Key Configuration |
|----------|------|-------------------|
| Namespace | `k8s/portal/portal-namespace.yaml` | `name: portal` |
| Frontend Deployment | `k8s/portal/portal-nginx.yaml` | `replicas: 1`, `image: nginx:1.27-alpine` |
| Frontend Service | `k8s/portal/portal-nginx.yaml` | `type: LoadBalancer`, `port: 80` |
| API Deployment | `k8s/portal/portal-hr-api.yaml` | `replicas: 1`, `image: portal-hr-api:v2` |
| API Service | `k8s/portal/portal-hr-api.yaml` | `type: ClusterIP`, `port: 3000` |
| DB Deployment | `k8s/portal/portal-postgres.yaml` | `replicas: 1`, `image: postgres:15-alpine` |
| DB Service | `k8s/portal/portal-postgres.yaml` | `type: ClusterIP`, `port: 5432` |
| ConfigMap | `k8s/portal/portal-frontend-configmap.yaml` | HTML, CSS, JS, nginx.conf |
| Secret | `k8s/portal/portal-db-secret.yaml` | DB connection credentials |

## Related Documentation

- [Network Diagram](./network-diagram.md)
- [Security Zones](./security-zones.md)
- [Data Flow Diagram](./data-flow.md)
- [Network Architecture Document](./NETWORK.md)
