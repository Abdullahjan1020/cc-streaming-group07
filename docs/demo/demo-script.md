# Group 07 — Project Demonstration Script

**Suggested duration:** 10–15 minutes

## 1. Introduction

Introduce the project as a FastAPI microservices platform demonstrating Kubernetes orchestration, API gateway integration, service-mesh traffic management, canary deployment, fault injection, and observability.

**Team:**
- Abdullah Jan — Team Leader
- Muhammad Rumman Ul Haq — Team Member

## 2. Show the Repository

```bash
cd ~/cc-streaming-group07
git status -sb
git log -1 --oneline
```

Explain the main directories:
- `services/` — FastAPI microservices.
- `kubernetes/` — Kubernetes resources and Kustomize configuration.
- `monitoring/` — Prometheus and Grafana configuration.
- `skywalking/` — SkyWalking configuration.
- `docs/` — technical documentation and validation evidence.

## 3. Show the Kubernetes Deployment

```bash
kubectl get nodes
kubectl get deployments -n group07
kubectl get pods -n group07 -o wide
kubectl get services -n group07
```

Point out the stable Product Service and its canary deployment.

## 4. Demonstrate Application Health

Use an existing service health-check method or an active port-forward. For example, after forwarding Product Service to localhost:

```bash
curl -i http://localhost:8002/health
```

Repeat for User on port 8001, Order on port 8003, and Notification on port 8004, using their respective port-forwards.

## 5. Demonstrate Canary Routing

```bash
kubectl get virtualservice product-service -n group07 -o yaml
kubectl get destinationrule -n group07
kubectl get deployments product-service product-service-canary -n group07
```

Explain the configured 90% stable and 10% canary split. The recorded 100-request test returned 90 stable and 10 canary responses.

The Product Service version response header is `X-Service-Version`.

## 6. Demonstrate Observability

```bash
curl -fsS http://localhost:19090/api/v1/targets |
python3 -c '
import json, sys
data = json.load(sys.stdin)
for target in data["data"]["activeTargets"]:
    print(target["health"], target["labels"].get("job", "unknown"))
'
```

If port-forwards are active, open:
- Prometheus: http://localhost:19090
- Grafana: http://localhost:13000

Explain the request counter and request-duration histogram exposed by the application services. Show SkyWalking UI and explain OAP and BanyanDB.

## 7. Demonstrate Fault Injection and Recovery

Show the recorded evidence in `docs/technical-report/project-validation-results.md`.

Discuss:
1. Kubernetes pod deletion and automatic recreation.
2. Controlled service scale-down and restoration.
3. Istio-injected five-second request delay.
4. Controlled HTTP 503 fault response and recovery.
5. Inspection of DestinationRule resilience settings.

Do not leave a fault-injection route active or a service scaled to zero. Use the recorded report instead of repeating disruptive experiments.

## 8. Performance Results

Recorded mesh comparison:

| Measurement | Mesh enabled | Destination sidecar disabled |
|---|---:|---:|
| Requests | 1,000 | 1,000 |
| Successful | 1,000 | 1,000 |
| Failed | 0 | 0 |
| Throughput | 112.86 req/s | 111.06 req/s |
| Average latency | 174.16 ms | 177.50 ms |

This was a small local Kind benchmark, not a production performance guarantee. The client remained mesh-enabled in both conditions.

## 9. Conclusion

Summarize:
- Independent microservices.
- Kubernetes deployment and recovery.
- Istio service-mesh security and traffic management.
- Stable/canary Product Service routing.
- Controlled chaos experiments.
- Prometheus, Grafana, and SkyWalking observability.

Mention that AKS deployment and production-scale testing remain outside the completed local validation scope.
