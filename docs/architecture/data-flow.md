# Data Flow Diagram

This document illustrates the data flows within the Innovatech AI Infrastructure, including employee onboarding/offboarding flows and API request flows.

## Employee Onboarding Flow

```mermaid
sequenceDiagram
    autonumber
    participant User as 👤 HR Admin
    participant Browser as 🌐 Browser
    participant LB as ⚖️ LoadBalancer
    participant Nginx as 📱 Nginx<br/>portal-frontend
    participant API as 🔧 HR API<br/>portal-hr-api
    participant DB as 🗄️ PostgreSQL<br/>portal-postgres
    participant Lambda as ⚡ Lambda<br/>hr-onboard

    User->>Browser: Fill onboarding form<br/>(name, email, dept, role)
    Browser->>LB: POST /api/onboard<br/>{"name", "email", "department", "role"}
    LB->>Nginx: Forward request (Port 80)
    Nginx->>API: Proxy to /onboard (Port 3000)
    
    Note over API: Validate request body
    
    alt Missing required fields
        API-->>Nginx: 400 Bad Request<br/>{"status": "error", "message": "Name and email required"}
        Nginx-->>Browser: Forward error response
        Browser-->>User: Display error
    else Valid request
        API->>DB: BEGIN TRANSACTION
        API->>DB: INSERT INTO employees<br/>ON CONFLICT (email) DO UPDATE
        DB-->>API: RETURNING employee record
        API->>DB: COMMIT
        
        Note over API: Prepare Lambda payload
        
        API->>Lambda: POST (HTTPS)<br/>{"id", "name", "email", "dept", "role", "status", "action": "onboard"}
        
        alt Lambda Success
            Lambda-->>API: {"status": "ok", "message": "..."}
        else Lambda Error
            Lambda-->>API: Error response
            Note over API: Log error, continue<br/>(non-blocking)
        end
        
        API-->>Nginx: 200 OK<br/>{"status": "ok", "employee": {...}, "automation": "..."}
        Nginx-->>Browser: Forward response
        Browser-->>User: Show success<br/>Refresh employee list
    end
```

## Employee Offboarding Flow

```mermaid
sequenceDiagram
    autonumber
    participant User as 👤 HR Admin
    participant Browser as 🌐 Browser
    participant LB as ⚖️ LoadBalancer
    participant Nginx as 📱 Nginx<br/>portal-frontend
    participant API as 🔧 HR API<br/>portal-hr-api
    participant DB as 🗄️ PostgreSQL<br/>portal-postgres
    participant Lambda as ⚡ Lambda<br/>hr-onboard

    User->>Browser: Submit offboarding form<br/>(email)
    Browser->>LB: POST /api/offboard<br/>{"email": "..."}
    LB->>Nginx: Forward request (Port 80)
    Nginx->>API: Proxy to /offboard (Port 3000)
    
    Note over API: Validate request body
    
    alt Missing email
        API-->>Nginx: 400 Bad Request<br/>{"status": "error", "message": "Email required"}
        Nginx-->>Browser: Forward error response
        Browser-->>User: Display error
    else Valid request
        API->>DB: UPDATE employees<br/>SET status = 'inactive'<br/>WHERE email = $1
        
        alt Employee not found
            DB-->>API: rowCount = 0
            API-->>Nginx: 404 Not Found<br/>{"status": "error", "message": "Employee not found"}
            Nginx-->>Browser: Forward error response
            Browser-->>User: Display "not found"
        else Employee found
            DB-->>API: RETURNING employee record
            
            Note over API: Prepare Lambda payload
            
            API->>Lambda: POST (HTTPS)<br/>{"id", "name", "email", "status": "inactive", "action": "offboard"}
            
            alt Lambda Success
                Lambda-->>API: {"status": "ok", "message": "..."}
            else Lambda Error
                Lambda-->>API: Error response
                Note over API: Log error, continue
            end
            
            API-->>Nginx: 200 OK<br/>{"status": "ok", "employee": {...}, "automation": "..."}
            Nginx-->>Browser: Forward response
            Browser-->>User: Show success<br/>Refresh employee list
        end
    end
```

## API Request Flow (3-Tier Architecture)

```mermaid
flowchart TB
    subgraph Tier1["Tier 1: Presentation Layer"]
        Browser["🌐 Browser"]
        LB["⚖️ LoadBalancer<br/>Port: 80"]
        Nginx["📱 Nginx Frontend<br/>Port: 80"]
    end

    subgraph Tier2["Tier 2: Application Layer"]
        API["🔧 HR API (Node.js)<br/>Port: 3000"]
        Routes["Routes:<br/>GET /health<br/>GET /employees<br/>POST /onboard<br/>POST /offboard"]
    end

    subgraph Tier3["Tier 3: Data Layer"]
        DB["🗄️ PostgreSQL<br/>Port: 5432"]
        Tables["Tables:<br/>employees"]
    end

    subgraph External["External Services"]
        Lambda["⚡ Lambda<br/>hr-onboard"]
    end

    Browser -->|"HTTP Request"| LB
    LB -->|"Port 80"| Nginx
    Nginx -->|"Static: /*, /*.html, /*.css, /*.js"| Browser
    Nginx -->|"/api/* → Port 3000"| API
    API --> Routes
    Routes -->|"SQL Queries"| DB
    DB --> Tables
    API -->|"HTTPS POST"| Lambda

    classDef tier1 fill:#e3f2fd,stroke:#1976d2
    classDef tier2 fill:#e8f5e9,stroke:#388e3c
    classDef tier3 fill:#fff3e0,stroke:#f57c00
    classDef external fill:#f3e5f5,stroke:#7b1fa2

    class Browser,LB,Nginx tier1
    class API,Routes tier2
    class DB,Tables tier3
    class Lambda external
```

## Lambda Automation Trigger Flow

```mermaid
flowchart LR
    subgraph Trigger["Trigger Event"]
        Onboard["POST /onboard"]
        Offboard["POST /offboard"]
    end

    subgraph API["HR API"]
        Handler["Request Handler"]
        DBOp["Database Operation"]
        LambdaClient["Lambda Client<br/>(lambdaClient.js)"]
    end

    subgraph Lambda["AWS Lambda"]
        LambdaFn["hr-onboard Function"]
        Automation["Automation Tasks:<br/>• Email notifications<br/>• Account provisioning<br/>• Access setup/revocation"]
    end

    Onboard --> Handler
    Offboard --> Handler
    Handler --> DBOp
    DBOp -->|"Success"| LambdaClient
    LambdaClient -->|"HTTPS POST<br/>Lambda Function URL"| LambdaFn
    LambdaFn --> Automation
    Automation -->|"Response"| LambdaClient

    style LambdaClient fill:#f3e5f5,stroke:#7b1fa2
    style LambdaFn fill:#f3e5f5,stroke:#7b1fa2
```

## Data Flow Summary Table

### Request Types

| Endpoint | Method | Source | Destination | Data | Response |
|----------|--------|--------|-------------|------|----------|
| `/` | GET | Browser | Nginx | - | HTML page |
| `/styles.css` | GET | Browser | Nginx | - | CSS file |
| `/script.js` | GET | Browser | Nginx | - | JavaScript file |
| `/api/health` | GET | Browser | HR API | - | Health status |
| `/api/employees` | GET | Browser | HR API → DB | - | Employee list |
| `/api/onboard` | POST | Browser | HR API → DB → Lambda | Employee data | Onboard result |
| `/api/offboard` | POST | Browser | HR API → DB → Lambda | Email | Offboard result |

### Data Entities

| Entity | Fields | Storage | Access Pattern |
|--------|--------|---------|----------------|
| Employee | id, name, email, department, role, status, created_at | PostgreSQL | CRUD operations |
| Lambda Event | id, name, email, department, role, status, action | Lambda payload | Event-driven |

## Database Schema

```mermaid
erDiagram
    EMPLOYEES {
        serial id PK
        text name
        text email UK
        text department
        text role
        text status
        timestamp created_at
    }
```

### Employee Status Values

| Status | Description | Triggered By |
|--------|-------------|--------------|
| `active` | Employee is currently active | POST /api/onboard |
| `inactive` | Employee has been offboarded | POST /api/offboard |

## Network Ports Used

| Component | Port | Protocol | Direction | Purpose |
|-----------|------|----------|-----------|---------|
| LoadBalancer | 80 | TCP | Inbound | HTTP from internet |
| Nginx | 80 | TCP | Inbound | HTTP from LoadBalancer |
| HR API | 3000 | TCP | Inbound | HTTP from Nginx |
| PostgreSQL | 5432 | TCP | Inbound | TCP from HR API |
| Lambda | 443 | TCP | Outbound | HTTPS to Lambda URL |

## Configuration References

| Component | Configuration File | Key Settings |
|-----------|-------------------|--------------|
| Nginx Proxy | `k8s/portal/portal-frontend-configmap.yaml` | `proxy_pass http://portal-hr-api-svc:3000/` |
| HR API | `k8s/portal/portal-hr-api.yaml` | `LAMBDA_ONBOARD_URL` environment variable |
| Database | `k8s/portal/portal-db-secret.yaml` | DB_HOST, DB_PORT, DB_NAME, DB_USER |
| Lambda Client | `app/hr-api/lambdaClient.js` | HTTPS POST to Lambda URL |

## Related Documentation

- [Network Diagram](./network-diagram.md)
- [Security Zones](./security-zones.md)
- [Kubernetes Network](./kubernetes-network.md)
- [Network Architecture Document](./NETWORK.md)
