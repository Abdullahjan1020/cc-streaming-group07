# Group 07 — Presentation Outline

**Suggested presentation length:** 8–10 minutes

## Slide 1 — Title

**Service Mesh Microservices Platform with APISIX, SkyWalking and Chaos Engineering**

Cloud Computing — Group 07

- Abdullah Jan — Team Leader
- Muhammad Rumman Ul Haq — Team Member

## Slide 2 — Problem and Objectives

- Build a modular application using independently deployable microservices.
- Manage workloads through Kubernetes.
- Secure and manage service-to-service communication.
- Support controlled canary releases.
- Observe requests, latency, and distributed traces.
- Validate recovery through controlled fault experiments.

## Slide 3 — Technology Stack

- FastAPI and Python
- Docker and Kubernetes (Kind)
- APISIX API Gateway
- Istio and Envoy
- MongoDB and Redis
- Prometheus and Grafana
- Apache SkyWalking and BanyanDB

## Slide 4 — Microservices

| Service | Port | Purpose |
|---|---:|---|
| User | 8001 | Authentication and user profiles |
| Product | 8002 | Product operations |
| Order | 8003 | Order operations |
| Notification | 8004 | Notification operations |

The Product Service also has a separately deployed canary version.

## Slide 5 — Architecture

Show `docs/architecture/architecture.md`.

Explain the API gateway, application services, data stores, Istio service mesh, metrics pipeline, and distributed tracing pipeline.

## Slide 6 — Canary Deployment

- Stable Product Service receives 90% of configured traffic.
- Canary Product Service receives 10%.
- Version response header distinguishes stable and canary responses.
- Recorded 100-request validation: 90 stable and 10 canary.

## Slide 7 — Security and Service Mesh

- Istio sidecars and Envoy traffic management.
- Strict mutual TLS configuration for application services.
- DestinationRules and connection-pool policies.
- Outlier-detection policy configuration.

Actual circuit-breaker overflow and endpoint ejection were not demonstrated.

## Slide 8 — Chaos Engineering

- Pod deletion and Kubernetes self-healing.
- Controlled service shutdown and restoration.
- Five-second injected latency.
- Injected HTTP 503 response.
- Recovery after removing the fault-injection route.

## Slide 9 — Monitoring and Performance

- Prometheus metrics from all four application services.
- Six of six Prometheus scrape targets healthy.
- Grafana connected to Prometheus.
- SkyWalking trace collection and BanyanDB storage.
- Recorded mesh comparison: 112.86 vs 111.06 requests/second.

Results come from a limited local Kind benchmark.

## Slide 10 — Conclusion and Future Work

**Completed:**
- Microservices deployment.
- API gateway and service-mesh configuration.
- Product canary release.
- Controlled fault experiments.
- Metrics, dashboards, and distributed tracing.
- Unit tests and technical validation report.

**Future work:**
- Deploy and validate on AKS.
- Add broader automated integration and resilience tests.
- Run repeated randomized performance benchmarks.
- Validate production-grade resource sizing and security settings.
