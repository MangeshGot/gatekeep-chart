# Gatekeep Helm Chart

This repository contains the Helm chart for deploying the **Gatekeep** secure full-stack JWT authentication portal onto a Kubernetes cluster (e.g., AWS EKS).

Gatekeep is a secure login/logout portal featuring:
*   **React (Vite + TS)** Frontend client.
*   **Express (Node.js + TS)** Backend API.
*   **AWS RDS (MySQL)** Database.

🔗 **Main Repository:** [MangeshGot/gatekeep](https://github.com/MangeshGot/gatekeep)

---

## 🏗️ Architecture & Traffic Flow

The chart deploys the application with the following architecture:

```mermaid
graph TD
    Client[Browser Client] -->|HTTP/HTTPS| Ingress[AWS ALB Ingress]
    Ingress -->|/api or /health| BackendSvc[Backend Service: gatekeep-api-service]
    Ingress -->|/| FrontendSvc[Frontend Service: gatekeep-frontend-service]
    BackendSvc -->|Port 5000| BackendPods[Backend Pods: gatekeep-api]
    FrontendSvc -->|Port 8080| FrontendPods[Frontend Pods: gatekeep-frontend]
    BackendPods -->|Port 3306| RDS[(AWS RDS MySQL Database)]
```

1. **Ingress (AWS ALB Controller):** Routes traffic based on paths:
   *   `/api` and its sub-paths are routed to the **Backend Service** on port `5000`.
   *   `/health` path is routed to the **Backend Service** on port `5000`.
   *   `/` (everything else) is routed to the **Frontend Service** on port `8080`.
2. **Frontend Deployment:** Serves the built React client using Nginx on port `80` (mapped to Service port `8080`).
3. **Backend Deployment:** Exposes the Express REST API on port `5000` (mapped to Service port `5000`). It establishes connection pools to the remote AWS RDS MySQL database.

---

## ⚙️ Configuration (`values.yaml`)

You can customize the deployment by modifying the keys in `values.yaml`:

### Frontend Configuration (`frontend`)
| Parameter | Description | Default |
|-----------|-------------|---------|
| `frontend.name` | Deployment and Service name | `gatekeep-frontend` |
| `frontend.replicas` | Number of replicas | `2` |
| `frontend.image` | Docker image name in ECR | `gatekeep-frontend` |
| `frontend.tag` | Docker image tag | `latest` |
| `frontend.aws_repo_url` | ECR Registry endpoint | `570197775598.dkr.ecr.us-east-1.amazonaws.com` |
| `frontend.service_type` | Kubernetes Service Type | `NodePort` |
| `frontend.servicePort` | Port exposed by Frontend Service | `8080` |
| `frontend.containerPort` | Port exposed by Frontend Container | `80` |

### Backend Configuration (`backend`)
| Parameter | Description | Default |
|-----------|-------------|---------|
| `backend.name` | Deployment and Service name | `gatekeep-api` |
| `backend.replicas` | Number of replicas | `2` |
| `backend.image` | Docker image name in ECR | `gatekeep-api` |
| `backend.tag` | Docker image tag | `latest` |
| `backend.aws_repo_url` | ECR Registry endpoint | `570197775598.dkr.ecr.us-east-1.amazonaws.com` |
| `backend.service_type` | Kubernetes Service Type | `NodePort` |
| `backend.containerPort` | Port exposed by Backend Service and Container | `5000` |

### Database Connection Configuration (`db`)
| Parameter | Description | Default |
|-----------|-------------|---------|
| `db.host` | Database connection host (AWS RDS Endpoint) | `"gatekeep-db-mysql.c05qe4y2yvys.us-east-1.rds.amazonaws.com"` |
| `db.port` | Database connection port | `"3306"` |
| `db.user` | Database user name | `"admin"` |
| `db.password` | Database password | `"8AyD>i9L-}=BFkG6n1=:"` |
| `db.name` | Database schema name | `"gatekeep_db"` |

### Session Security Configuration (`jwt`)
| Parameter | Description | Default |
|-----------|-------------|---------|
| `jwt.secret` | Secret key used for signing JSON Web Tokens | `"super_secret_key_change_me_in_production_12345"` |
| `jwt.expiresIn` | Token validity duration | `"24h"` |

### Ingress Configuration (`ingress`)
| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable/Disable creation of Ingress resource | `true` |
| `ingress.className` | Ingress Controller Class (e.g. `alb`) | `alb` |
| `ingress.annotations` | Custom Annotations (required for AWS Load Balancer Controller) | Scheme: `internet-facing`, Target-Type: `ip` |

---

## 🚀 Deployment Instructions

### 1. Prerequisites
*   A running Kubernetes cluster (e.g. EKS)
*   [Helm](https://helm.sh/docs/intro/install/) CLI installed
*   AWS Load Balancer Controller installed on the cluster (for Ingress)

### 2. Lint and Validate the Chart
Before executing the deployment, verify the template syntax:
```bash
# Validate chart rules
helm lint .

# Preview generated manifests
helm template .
```

### 3. Install the Chart
To install the Helm chart under the name `gatekeep` in the `default` namespace:
```bash
helm install gatekeep .
```

To upgrade an existing installation:
```bash
helm upgrade gatekeep .
```

To override values on the command line:
```bash
helm upgrade gatekeep . \
  --set db.password="my-new-secure-password" \
  --set jwt.secret="another-secure-secret-key"
```

### 4. Uninstall
To remove the application resources:
```bash
helm uninstall gatekeep
```
