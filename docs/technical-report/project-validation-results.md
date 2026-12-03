# Project Validation and Experiment Results

## 1. Environment

The project was validated on a local Kubernetes Kind cluster.

- Namespace: `group07`
- Service mesh: Istio
- API gateway: Apache APISIX
- Observability: Apache SkyWalking
- Application: Group 07 microservices platform

These results describe the local environment, not a production AKS deployment.

## 2. Product Service Canary Release

### Implementation

A separate canary Deployment and Service were added:

- Stable Deployment: `product-service`
- Canary Deployment: `product-service-canary`
- Canary Service: `product-service-canary`

Istio traffic splitting was configured as:

| Destination | Traffic weight |
|---|---:|
| Stable Product Service | 90% |
| Canary Product Service | 10% |

A canary DestinationRule was configured with `ISTIO_MUTUAL` TLS.

The Product Service also returns an `X-Service-Version` response header to identify
the version handling a request.

### Validation

- Stable health endpoint returned HTTP 200 through the service mesh.
- Canary health endpoint returned HTTP 200 through the service mesh.
- A 100-request routing test observed:
  - 90 stable responses
  - 10 canary responses
- Canary telemetry appeared in SkyWalking.
- The canary service showed an APDEX of 1.0 and an error rate of 0%
  in the observed dashboard.

The routing test demonstrates the configured 90/10 split in that sample.
It does not guarantee an exact ratio for every request sample.

## 3. Chaos Engineering Experiments

All experiments were performed in a controlled local environment.
The original replica counts were restored after testing.

### Experiment 1: Stable pod failure

Procedure:
1. Increased the stable Product Service Deployment to two replicas.
2. Deleted one stable pod.
3. Observed Kubernetes create a replacement pod.
4. Checked Deployment availability and service health.

Results:
- Kubernetes recreated the deleted pod.
- Stable Deployment returned to 2/2 available replicas.
- 50 health requests returned HTTP 200.

Conclusion: Kubernetes self-healing successfully restored the stable workload.

### Experiment 2: Canary pod failure

Procedure:
1. Increased the canary Deployment to two replicas.
2. Deleted one canary pod.
3. Observed the replacement pod and Service endpoints.
4. Checked canary health.

Results:
- Kubernetes created a replacement canary pod.
- Canary Deployment returned to 2/2 available replicas.
- The canary health endpoint returned HTTP 200.
- The response included `X-Service-Version: canary`.

Conclusion: Kubernetes self-healing successfully restored the canary workload.

### Experiment 3: Complete canary outage

Procedure:
1. Scaled the canary Deployment to zero replicas.
2. Confirmed that the canary Service had no endpoints.
3. Sent 100 requests through the main Product Service hostname.
4. Restored the canary Deployment.

Results:

| HTTP status | Requests |
|---|---:|
| 200 | 92 |
| 503 | 8 |
| Total | 100 |

The failures demonstrate that requests routed to the unavailable canary did not
automatically fall back to the stable destination.

The canary Deployment was restored successfully. Both stable and canary
Deployments were returned to one replica.

Conclusion: The experiment demonstrated the effect of canary unavailability and
the importance of health-aware traffic management. Automatic fallback was not
demonstrated.

## 4. Performance Benchmark

### Sequential test

A sequential test was performed using 100 requests.

| Metric | Result |
|---|---:|
| Total requests | 100 |
| Successful requests | 100 |
| Failed requests | 0 |
| Average response time | 4.1 ms |
| Minimum response time | 3.5 ms |
| Maximum response time | 8.8 ms |

### Concurrent test

A concurrent curl test used 10 workers, each sending 50 requests.

| Metric | Result |
|---|---:|
| Total requests | 500 |
| Concurrent workers | 10 |
| Successful requests | 500 |
| Failed requests | 0 |
| Success rate | 100% |
| Average response time | 27.4 ms |
| Minimum response time | 3.6 ms |
| Maximum response time | 91.9 ms |

The concurrent test showed higher average response time than the sequential test,
as expected under concurrent request load.

These measurements are basic curl benchmark results. They are not a full-scale
load test or a formal throughput measurement.

### Benchmark limitations

The following measurements and integrations remain outstanding:

- P50, P95, and P99 latency percentiles.
- Formal requests-per-second throughput.
- A service-mesh versus non-mesh performance comparison.
- Prometheus metrics collection and Grafana dashboards.
- Kubernetes CPU and memory usage measurements.

The Kubernetes Metrics API was unavailable during the benchmark, so resource
utilization was not reported.

## 5. Observability

SkyWalking was deployed and its UI was verified.

The canary service was visible in SkyWalking, including its health endpoint and
observed service metrics.

The project has not yet completed Prometheus and Grafana integration.
SkyWalking evidence should not be interpreted as evidence that Prometheus and
Grafana are deployed.

## 6. Final State

After the experiments:

- Stable Product Service: 1 replica.
- Canary Product Service: 1 replica.
- Both Deployments completed their rollouts successfully.
- The canary routing configuration remained at 90/10.
- No database or persistent application data was intentionally deleted.

## 7. Summary

The local project validation demonstrated:

1. Istio-based 90/10 canary traffic distribution.
2. Stable and canary workload health through the service mesh.
3. Kubernetes self-healing after stable and canary pod deletion.
4. Observable behavior during complete canary unavailability.
5. Successful sequential and concurrent HTTP benchmark tests.
6. SkyWalking visibility for the canary service.

Further work is required for percentile-based load testing, formal throughput
measurement, Prometheus/Grafana integration, and service-mesh overhead comparison.
