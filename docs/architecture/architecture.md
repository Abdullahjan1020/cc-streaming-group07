# Group 07 — System Architecture

## 1. Overview

This project implements a containerized microservices platform using FastAPI, Kubernetes, APISIX, Istio, MongoDB, Redis, Prometheus, Grafana, and Apache SkyWalking.

Kubernetes manages application workloads. APISIX provides API gateway functionality. Istio and Envoy manage service-to-service communication and mutual TLS. Prometheus and Grafana provide metrics monitoring, while SkyWalking provides distributed tracing.

## 2. Logical Architecture

```mermaid
flowchart TB
    Client[API Client] --> Gateway[APISIX API Gateway]

    subgraph K8s[Kubernetes Kind Cluster]
        subgraph Services[FastAPI Services and Istio Mesh]
            User[User Service :8001]
            Product[Product Service :8002]
            Canary[Product Canary :8002]
            Order[Order Service :8003]
            Notification[Notification Service :8004]
        end

        Mongo[(MongoDB)]
        Redis[(Redis)]
        Prometheus[Prometheus]
        Grafana[Grafana]

        subgraph Tracing[SkyWalking]
            OAP[OAP]
            BanyanDB[(BanyanDB)]
            UI[SkyWalking UI]
        end
    end

    Gateway --> User
    Gateway --> Product
    Gateway --> Order
    Gateway --> Notification

    Product -. 90% stable / 10% canary .-> Canary

    User --> Mongo
    Product --> Mongo
    Product --> Redis
    Order --> Mongo
    Order --> Product
    Order --> Notification
    Notification --> Mongo
    Notification --> Redis

    User -. metrics .-> Prometheus
    Product -. metrics .-> Prometheus
    Canary -. metrics .-> Prometheus
    Order -. metrics .-> Prometheus
    Notification -. metrics .-> Prometheus
    Prometheus --> Grafana

    User -. traces .-> OAP
    Product -. traces .-> OAP
    Order -. traces .-> OAP
    Notification -. traces .-> OAP
    OAP --> BanyanDB
    BanyanDB --> UI


3. Application Components
Component	Responsibility
User Service	User registration, authentication, and profiles
Product Service	Product information and operations
Product Canary	Candidate Product Service version
Order Service	Order operations
Notification Service	Notification operations
MongoDB	Persistent application data
Redis	In-memory data and caching support

4. Traffic Management and Security
The project configures:
- Istio mutual TLS for application service communication.
- Strict PeerAuthentication for the main application services.
- DestinationRules for stable and canary Product Service destinations.
- A Product Service VirtualService with a 90% stable and 10% canary split.
- Connection-pool and outlier-detection policies.
The canary split was validated using 100 requests, producing 90 stable and 10 canary responses.

Actual circuit-breaker overflow and endpoint ejection were not demonstrated in the final validation.
5. Observability
Each of the four application services exposes a Prometheus metrics endpoint.

Metrics include:
- http_requests_total
- http_request_duration_seconds
Prometheus scrapes the four application services and itself. Grafana is configured with Prometheus as a data source.

The final recorded Prometheus check showed all six scrape targets healthy.

Apache SkyWalking collects distributed traces through OAP and stores trace data in BanyanDB. The SkyWalking UI provides an interface for inspecting traces.
6. Reliability and Fault Testing
Project validation includes:
- Kubernetes pod self-healing after pod deletion.
- Controlled service shutdown and recovery through replica scaling.
- Istio-injected request latency.
- Controlled HTTP 503 responses.
- Product canary routing and outage testing.
- Inspection of configured Istio resilience policies.
7. Deployment Scope and Limitations
The validated environment is a single-node local Kind cluster. An AKS deployment has not been performed.

Performance measurements are local benchmark results, not production capacity guarantees. The mesh comparison used a limited number of runs and a client that remained mesh-enabled in both test conditions.
