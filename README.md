# Group 07 — Service Mesh Microservices Platform

A cloud-native microservices platform built for the SE-315 Cloud Computing semester project. The system contains four FastAPI services, Apache APISIX as the API gateway, Kubernetes for orchestration, Istio/Envoy for service-to-service traffic management and mutual TLS configuration, and Apache SkyWalking for distributed tracing.

**Project:** Service Mesh Microservices Platform with APISIX, SkyWalking and Chaos Engineering
**Group:** 07
**Members:** Abdullah Jan (Leader), Muhammad Rumman Ul Haq
**Repository:** https://github.com/Abdullahjan1020/cc-streaming-group07

---

## 1. Project Overview

The goal is to demonstrate how a distributed application can be built, deployed, observed, and made more resilient using cloud-native technologies.

A client sends requests through APISIX. The gateway forwards each request to the appropriate microservice. The services communicate with one another where needed, store application data in MongoDB, and use Redis for caching/session-related data. Kubernetes runs the workloads, Istio/Envoy manages service-to-service communication, and SkyWalking collects distributed traces.

The project also includes resilience policies such as rate limiting and circuit breaking. Canary releases, controlled fault-injection experiments, performance benchmarks, and observability have been implemented and validated in the local environment.

### Project objectives

- Build and deploy four independent microservices.
- Route external API traffic through Apache APISIX.
- Run the platform on Kubernetes.
- Manage service-to-service traffic with Istio and Envoy.
- Configure service identity and mTLS policies.
- Trace cross-service requests with Apache SkyWalking.
- Apply rate limiting and circuit-breaker policies.
- Implement a canary release workflow.
- Run controlled fault-injection experiments.
- Measure latency, throughput, and service-mesh overhead.

## 2. Architecture

```text
                         Client
                           |
                           v
                    Apache APISIX
                     API Gateway
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         User Service  Product Service  Order Service
             |             ^             |
             |             |             |
             |             +-------------+
             |                           |
             |                           v
             |                   Notification Service
             |                           |
             +-------------+-------------+
                           |
                 MongoDB and Redis

       Kubernetes runs the application workloads.
       Istio / Envoy manages service-to-service traffic.
       Apache SkyWalking collects distributed traces.
```

**Request example:** An order request reaches APISIX and is routed to Order Service. Order Service checks product availability through Product Service, creates the order, and triggers Notification Service to record an order-created notification. The cross-service request can be inspected through SkyWalking traces.

## 3. Technology Stack

| Area | Technology |
|---|---|
| Application services | Python 3.12, FastAPI, Uvicorn |
| Primary database | MongoDB |
| Cache / session support | Redis |
| API gateway | Apache APISIX 3.12 |
| Gateway configuration store | etcd |
| Containers | Docker |
| Orchestration | Kubernetes (local Kind cluster) |
| Service mesh | Istio 1.32 / Envoy |
| Distributed tracing | Apache SkyWalking 11 / Horizon UI |
| Trace storage | Apache BanyanDB |
| Testing | Pytest, HTTPX |
| Monitoring / metrics | Prometheus, Grafana |
| Performance testing | Python concurrent HTTP benchmark scripts |

MongoDB is the project's primary database. PostgreSQL and Motor are not used.

## 4. Microservices

| Service | Port | Database | Responsibility |
|---|---:|---|---|
| User Service | 8001 | `user_db` | Registration, authentication, and user profiles |
| Product Service | 8002 | `product_db` | Product creation, listing, retrieval, updates, and deletion |
| Order Service | 8003 | `order_db` | Order creation/retrieval, status updates, and product availability checks |
| Notification Service | 8004 | `notification_db` | Notification creation and notification history |

### Main API endpoints

| Service | Endpoints |
|---|---|
| User | `POST /users/register`, `POST /auth/login`, `GET /users/me`, `GET /health` |
| Product | `POST /products`, `GET /products`, `GET /products/{product_id}`, `PATCH /products/{product_id}`, `DELETE /products/{product_id}`, `GET /health` |
| Order | `POST /orders`, `GET /orders/{order_id}`, `GET /users/{user_id}/orders`, `PATCH /orders/{order_id}/status`, `GET /health` |
| Notification | `POST /notifications`, `GET /notifications`, `GET /health` |

## 5. Current Implementation Status

This status reflects work completed and tested in the local Kind/Kubernetes environment. A configured feature is not automatically considered fully validated under every failure condition.

| Component / milestone | Status |
|---|---|
| Four FastAPI microservices | Implemented |
| MongoDB and Redis | Deployed in local Kubernetes |
| Docker images for the four services | Built for local use |
| APISIX gateway and Kubernetes routes | Deployed and tested |
| Service-to-service order workflow | Tested successfully |
| Orders rate limiting | Configured and tested (60 requests / 60 seconds per source IP; excess requests return 429) |
| APISIX circuit breaker | Configured and failure/recovery behavior tested |
| Kubernetes Kind cluster | Running locally |
| Istio / Envoy sidecar injection | Enabled for APISIX and the four application services |
| Istio PeerAuthentication | Applied; application services use STRICT and APISIX has port-specific policies |
| Istio DestinationRules / VirtualServices | Applied |
| Envoy proxy connectivity and TLS configuration | Inspected; active certificates and TLS configuration confirmed |
| SkyWalking tracing | Deployed; four services registered and cross-service order trace observed |
| Canary release | Completed — 90/10 Istio routing validated |
| Controlled chaos / fault-injection experiments | Completed — five final experiments, plus three preliminary experiments |
| Performance benchmarks | Health-endpoint benchmarks completed with throughput and P95 latency; dedicated mesh-overhead comparison remains |
| Prometheus / Grafana dashboards | Deployed and validated — six Prometheus targets UP; Grafana dashboard created |
| AKS deployment | Not performed; local Kind is the current development environment |
| Technical report, presentation, and demo video | Validation report updated; presentation and demo video remain |

**Validation note:** Istio policies, proxy connectivity, certificates, and successful application traffic have been checked. A separate negative test proving that plaintext traffic is rejected by STRICT policies has not yet been completed.

## 6. Repository Layout

```text
.
├── apisix/                  # APISIX configuration and route definitions
├── infrastructure/          # Supporting infrastructure configuration
├── istio/
│   ├── routing/             # DestinationRules and VirtualServices
│   ├── resilience/          # PeerAuthentication and resilience policies
│   ├── gateway/              # Gateway-related configuration
│   └── fault-injection/      # Fault-injection configuration area
├── kubernetes/
│   ├── base/                # Namespace, services, deployments, data stores, APISIX
│   └── overlays/             # Environment-specific overlays
├── monitoring/
│   ├── prometheus/           # Prometheus scrape configuration
│   └── grafana/              # Grafana configuration and dashboard provisioning
├── services/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── notification-service/
│   └── shared/
├── skywalking/               # SkyWalking deployment notes and values
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── load/
├── scripts/                  # Helper and validation scripts
├── docs/                     # Architecture, deployment, report and demo material
├── presentation/
├── docker-compose.yml
├── pyproject.toml
└── README.md
```

## 7. Prerequisites

For the local Docker Compose environment:

- Docker Engine or Docker Desktop with Docker Compose.
- Git.

For the Kubernetes environment:

- Docker
- kubectl
- Kind
- Helm
- Istio CLI (`istioctl`)

The current development/test setup uses a local Kind cluster named `group07`, with workloads in the `group07` namespace. Azure Kubernetes Service is not required for local development.

## 8. Run Locally with Docker Compose

1. Clone the repository:

   ```bash
   git clone https://github.com/Abdullahjan1020/cc-streaming-group07.git
   cd cc-streaming-group07
   ```

2. Create a local environment file from the template:

   **Linux / macOS / WSL**
   ```bash
   cp .env.example .env
   ```

   **PowerShell**
   ```powershell
   Copy-Item .env.example .env
   ```

3. Review the values in `.env`. Use local development secrets; never commit the populated file.

4. Build and start the stack:

   ```bash
   docker compose up -d --build
   ```

5. Check the containers:

   ```bash
   docker compose ps
   ```

6. Check service health:

   ```bash
   curl http://127.0.0.1:8001/health
   curl http://127.0.0.1:8002/health
   curl http://127.0.0.1:8003/health
   curl http://127.0.0.1:8004/health
   ```

The local APISIX gateway listens on `http://127.0.0.1:8000` when the Compose stack is running.

To stop the stack while preserving named-volume data:

```bash
docker compose down
```

Do not use `docker compose down -v` unless you intentionally want to remove the persisted local database volumes.

## 9. Deploy to the Local Kubernetes Cluster

The Kubernetes base manifests are under `kubernetes/base/`. The current lab setup uses Kind and the `group07` namespace.

Check the active cluster and namespace:

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -n group07
```

Apply the base manifests:

```bash
kubectl apply -k kubernetes/base
```

Check workloads and services:

```bash
kubectl get deployments -n group07
kubectl get pods -n group07 -o wide
kubectl get services -n group07
```

### Deploy Prometheus and Grafana

Prometheus and Grafana are maintained in `monitoring/` and deployed separately from the Kubernetes base Kustomize bundle.

Apply their manifests:

```bash
kubectl apply -f monitoring/prometheus/prometheus.yaml
kubectl apply -f monitoring/grafana/grafana.yaml
```

Verify the monitoring workloads:

```bash
kubectl get pods -n group07
kubectl get services -n group07
```

Access the web interfaces using separate WSL terminals:

```bash
kubectl port-forward -n group07 service/prometheus 19090:9090
```

```bash
kubectl port-forward -n group07 service/grafana 13000:3000
```

Open Prometheus at `http://localhost:19090` and Grafana at `http://localhost:13000`.

The application images must be available to the Kind node before starting workloads. Build images from the service directories and load them into the Kind cluster when required:

```bash
docker build -t group07/user-service:latest ./services/user-service
docker build -t group07/product-service:latest ./services/product-service
docker build -t group07/order-service:latest ./services/order-service
docker build -t group07/notification-service:latest ./services/notification-service

kind load docker-image group07/user-service:latest --name group07
kind load docker-image group07/product-service:latest --name group07
kind load docker-image group07/order-service:latest --name group07
kind load docker-image group07/notification-service:latest --name group07
```

If the cluster already has the required images, do not rebuild or reload them unnecessarily.

## 10. APISIX Gateway

APISIX is the external entry point for the application. Kubernetes routes forward requests to the corresponding Kubernetes Service.

| Gateway path | Upstream service |
|---|---|
| `/gateway/health` | User Service |
| `/api/users`, `/api/auth` | User Service |
| `/api/products` | Product Service |
| `/api/orders`, `/api/users/{user_id}/orders` | Order Service |
| `/api/notifications` | Notification Service |

The Orders route has the following resilience configuration:

- **Rate limiting:** 60 requests per 60-second window per source IP; rejected requests receive HTTP 429.
- **Circuit breaker:** configured to open after three unhealthy upstream responses and return HTTP 503 while open; configured healthy responses allow recovery.

The Kubernetes APISIX configuration is maintained separately from the Docker Compose route configuration. See `apisix/` and `kubernetes/base/apisix/` before changing gateway routes.

## 11. Istio and Envoy Service Mesh

Istio manages internal service-to-service communication through Envoy sidecar proxies.

The repository's Istio manifests include:

- PeerAuthentication policies.
- DestinationRules with mutual-TLS upstream configuration.
- VirtualServices for internal application services.
- Connection-pool and outlier-detection settings.

The current local cluster has Istio 1.32.0. Sidecars are connected for APISIX and the four application services. Application services use STRICT PeerAuthentication. APISIX has port-specific policy: public gateway port 9080 is excluded from mTLS, while admin port 9180 uses STRICT policy.

Apply or inspect the Istio configuration only after confirming the target cluster and namespace:

```bash
kubectl apply -f istio/routing/destination-rules.yaml
kubectl apply -f istio/routing/virtual-services.yaml
kubectl apply -f istio/resilience/peer-authentication.yaml

istioctl proxy-status
istioctl analyze -n group07
```

These commands apply the current repository manifests; review diffs before applying future changes to a running cluster.

## 12. SkyWalking Distributed Tracing

Apache SkyWalking is used to observe requests that cross service boundaries. The Python services are instrumented with the SkyWalking Python agent and report traces to the OAP collector. Trace data is stored in BanyanDB and viewed through the Horizon UI.

The local deployment has been brought up in the `group07` namespace. All four services have been registered, and a cross-service order trace involving Order, Product, and Notification services has been observed.

See `skywalking/README.md` and `skywalking/values.yaml` for repository-side deployment notes and configuration.

See the [Project Validation and Experiment Results](technical-report/project-validation-results.md) for canary, chaos engineering, and benchmark evidence.

## 13. Tests

Install the project and development dependencies in a virtual environment:

```bash
python -m pip install -e ".[dev]"
```

Run unit tests:

```bash
python -m pytest tests/unit -v
```

Check installed dependencies:

```bash
python -m pip check
```

For live Kubernetes integration tests, ensure the target cluster is the intended local Kind cluster and that required services are healthy before sending requests.

## 14. Security

- Do not commit `.env`, real API keys, JWT secrets, passwords, certificates, private keys, or Kubernetes Secret values.
- Use `.env.example` only for non-sensitive placeholders.
- Create real Kubernetes Secrets locally or through a secure deployment process.
- Keep APISIX Admin API credentials private.
- Use non-root containers for application workloads.
- Review third-party image versions and configuration before production deployment.

## 15. Remaining Work

The following items remain open:

1. Perform a dedicated service-mesh versus non-mesh performance comparison.
2. Perform full application-workload benchmarking beyond health endpoints.
3. Capture CPU and memory measurements when the Kubernetes Metrics API is available.
4. Complete the academic presentation slides and 5–8 minute demo video.

Completed canary, chaos engineering, and initial benchmark results are documented in
[Project Validation and Experiment Results](technical-report/project-validation-results.md).

AKS deployment has not been performed; local Kind remains the validated development environment.

## 16. Team

- **Abdullah Jan** — Team Leader
- **Muhammad Rumman Ul Haq** — Team Member

## License

This project is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
