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

## 3. Preliminary Chaos Engineering Experiments (Earlier Validation)

All experiments were performed in a controlled local environment.
The original replica counts were restored after testing.

### Preliminary Experiment 1: Stable pod failure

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

### Preliminary Experiment 2: Canary pod failure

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

### Preliminary Experiment 3: Complete canary outage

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

These initial measurements are basic curl benchmark results, not a full-scale
application workload test. Subsequent benchmark runs recorded throughput and P95 latency.

### Benchmark limitations

Subsequent validation established the following:

- Later benchmark runs recorded median and P95 latency.
- Later benchmark runs recorded requests-per-second throughput.
- A dedicated service-mesh versus non-mesh comparison remains outstanding.
- CPU and memory measurements remain outstanding because the Metrics API was unavailable.

The Kubernetes Metrics API was unavailable during the benchmark, so resource
utilization was not reported.

## 5. Observability

SkyWalking was deployed and its UI was verified.

The canary service was visible in SkyWalking, including its health endpoint and
observed service metrics.

Prometheus and Grafana were subsequently deployed and validated. All six configured Prometheus scrape targets were UP. The Grafana dashboard includes target health, request rate, P95 latency, HTTP 5xx rate, and stable-versus-canary traffic.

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
7. Prometheus and Grafana validation with six healthy scrape targets.
8. Additional stable, canary, and notification benchmark runs with throughput and P95 results.
9. Controlled Istio latency injection and HTTP 503 fault-injection tests, followed by successful recovery.
10. Istio resilience-policy configuration validation for stable and canary destinations.

Remaining work includes a dedicated mesh-overhead comparison, full application-workload
benchmarking, and CPU/memory measurements when the Metrics API is available.
The academic presentation and demo video also remain to be completed.

## Final Chaos Engineering Experiment 1: Kubernetes Pod Self-Healing

**Date:** 2026-12-06

**Objective:** Verify that Kubernetes automatically replaces a failed notification-service pod.

**Fault injected:** Manually deleted the running notification-service pod.

**Before failure:**
- Deployment availability: 1/1
- Pod: notification-service-9c47b9488-2t5nh
- Pod IP: 10.244.0.12
- Service endpoint: 10.244.0.12:8004

**Recovery observations:**
- Kubernetes automatically created a replacement pod.
- Replacement pod: notification-service-9c47b9488-dcmpg
- Replacement pod IP: 10.244.0.20
- Replacement reached 2/2 Running.
- Deployment returned to 1/1 available.
- Service endpoint updated to 10.244.0.20:8004.
- Replacement was observed running 21 seconds after deletion.

**Result:** PASS

**Conclusion:** Kubernetes successfully restored the desired replica count and updated the service endpoint without manual intervention.

## Final Chaos Engineering Experiment 2: Service Shutdown and Recovery

**Date:** 2026-12-06

**Objective:** Verify service recovery after deliberately scaling notification-service to zero replicas.

**Fault injected:**
- Scaled notification-service from 1 replica to 0.
- Confirmed the existing pod entered Terminating.
- Confirmed the service had no endpoints.

**Recovery procedure:**
- Scaled notification-service back to 1 replica.
- Kubernetes successfully completed the deployment rollout.

**Recovery evidence:**
- Replacement pod: notification-service-9c47b9488-xfbsp
- Pod readiness: 2/2 Running
- Pod restarts: 0
- Deployment availability: 1/1
- Restored service endpoint: 10.244.0.21:8004

**Result:** PASS

**Conclusion:** The notification service successfully recovered after a deliberate shutdown. Kubernetes recreated the pod and restored the service endpoint without manual pod creation.

## Performance Benchmark 1: Product Service

**Date:** 2026-12-07

**Test endpoint:** GET /health
**Test method:** Python concurrent HTTP requests through Kubernetes port-forward
**Total requests:** 500
**Concurrent workers:** 20

| Metric | Result |
|---|---:|
| Successful requests | 500 |
| Failed requests | 0 |
| HTTP status | 200 |
| Test duration | 4.096 seconds |
| Throughput | 122.06 requests/sec |
| Average latency | 162.22 ms |
| Median latency | 188.21 ms |
| P95 latency | 200.41 ms |
| Error rate | 0.00% |

**Conclusion:** Product Service successfully handled all 500 benchmark health-check requests with no HTTP errors under the tested concurrency.

**Note:** Measurements were collected from the local client through Kubernetes port-forward and represent health-endpoint performance, not full application workload performance.

## Performance Benchmark 2: Product Canary Service

**Date:** 2026-12-07

**Test endpoint:** GET /health
**Test method:** Python concurrent HTTP requests through Kubernetes port-forward
**Total requests:** 500
**Concurrent workers:** 20

| Metric | Result |
|---|---:|
| Successful requests | 496 |
| Failed requests | 4 |
| Throughput | 93.87 requests/sec |
| Average latency | 209.91 ms |
| Median latency | 201.11 ms |
| P95 latency | 290.96 ms |
| Error rate | 0.80% |

## Stable vs Canary Performance Comparison

| Metric | Stable | Canary |
|---|---:|---:|
| Total requests | 500 | 500 |
| Successful requests | 500 | 496 |
| Failed requests | 0 | 4 |
| Throughput (req/sec) | 122.06 | 93.87 |
| Average latency (ms) | 162.22 | 209.91 |
| Median latency (ms) | 188.21 | 201.11 |
| P95 latency (ms) | 200.41 | 290.96 |
| Error rate | 0.00% | 0.80% |

**Initial observation:** Stable showed higher throughput and lower latency in this test. Canary returned four HTTP errors. Further repeated testing and error investigation are required before drawing a definitive performance conclusion.

**Limitations:** These tests used the health endpoint and local Kubernetes port-forward. They do not represent full application workload performance.

## Performance Benchmark 3: Product Canary Retest

Date: 2026-12-07

Purpose: Repeat the canary benchmark to investigate the four failures observed during the initial test.

Test configuration:
- Endpoint: GET /health
- Total requests: 500
- Concurrent workers: 20
- Access method: Kubernetes port-forward
- Result: PASS

Results:
- Successful requests: 500
- Failed requests: 0
- HTTP status: 200 (500 responses)
- Duration: 4.408 seconds
- Throughput: 113.44 requests/second
- Average latency: 173.91 ms
- P95 latency: 202.38 ms
- Error rate: 0%

Observation:
The retest reproduced no failures. The four HTTP errors from the initial canary benchmark were transient and could not be reproduced. Stable and canary performance was relatively close, with stable showing higher throughput and slightly lower latency in the measured runs.

Limitation:
Measurements were collected using the health endpoint through a local Kubernetes port-forward. Results may vary between runs and do not represent a complete production workload.

## Performance Benchmark 4: Service Endpoint on Port 18003

Date: 2026-12-07

Test configuration:
- Endpoint: GET /health
- Total requests: 500
- Concurrent workers: 20
- Warm-up requests: 10
- Access method: Kubernetes port-forward
- Response version header: canary
- Result: PASS

Results:
- Successful requests: 500
- Failed requests: 0
- HTTP status: 200 (500 responses)
- Duration: 4.342 seconds
- Throughput: 115.15 requests/second
- Average latency: 171.23 ms
- Median latency: 193.40 ms
- P95 latency: 199.31 ms
- Error rate: 0%

Observation:
The endpoint completed all 500 requests successfully with no errors. The response included X-Service-Version: canary, so the result is recorded as the version actually served rather than assumed to be stable.

Limitation:
This benchmark measures the health endpoint through a local Kubernetes port-forward, not a complete application workload.

## Performance Benchmark 5: Notification Service

Date: 2026-12-07

Test configuration:
- Endpoint: GET /health
- Total requests: 500
- Concurrent workers: 20
- Warm-up requests: 10
- Access method: Kubernetes port-forward
- Result: PARTIAL PASS

Results:
- Successful requests: 496
- Failed requests: 4
- HTTP 200 responses: 496
- HTTP 500 responses: 4
- Duration: 4.940 seconds
- Throughput: 101.21 requests/second
- Average latency: 196.73 ms
- Median latency: 185.83 ms
- P95 latency: 313.00 ms
- Error rate: 0.80%

Observation:
The notification service handled most requests successfully, but four requests returned HTTP 500. These server-side errors require further investigation.

Limitation:
This benchmark measures the health endpoint through a local Kubernetes port-forward, not a complete application workload.

## Performance Benchmark 6: Notification Service Retest

Date: 2026-12-07

Purpose: Repeat the notification service benchmark after four HTTP 500 errors were observed in the initial run.

Test configuration:
- Endpoint: GET /health
- Total requests: 500
- Concurrent workers: 20
- Warm-up requests: 10
- Access method: Kubernetes port-forward
- Result: PASS

Results:
- Successful requests: 500
- Failed requests: 0
- HTTP status: 200 (500 responses)
- Duration: 3.819 seconds
- Throughput: 130.92 requests/second
- Average latency: 150.38 ms
- Median latency: 186.17 ms
- P95 latency: 195.62 ms
- Error rate: 0%

Comparison:
The initial run recorded four HTTP 500 errors (0.80% error rate). The retest completed all requests successfully. The original errors were not reproduced, and their exact cause remains unconfirmed.

Limitation:
This benchmark measures the health endpoint through a local Kubernetes port-forward, not a complete application workload.

## Prometheus and Grafana Observability Validation
Date: 2026-12-07
Result: PASS

Prometheus target health:
- Total scrape targets: 6
- Healthy targets: 6
- Unhealthy targets: 0

Application metrics:
- User service: 14 HTTP requests observed
- Order service: 14 HTTP requests observed
- Product stable: 14 HTTP requests observed
- Product canary: 13 HTTP requests observed
- Notification service: 12 HTTP requests observed
- HTTP request metric series: 5
- HTTP request duration histogram bucket series: 75

Monitoring infrastructure:
- Prometheus: Running
- Grafana: Running
- Grafana Prometheus datasource: Configured
- Group 07 monitoring dashboard: Created

Conclusion:
All six Prometheus scrape targets were healthy. HTTP request counters and response-duration histogram metrics were successfully collected from all five application targets. The monitoring stack is operational.

## Final Chaos Engineering Experiment 3: Istio Controlled Latency Injection
Date: 2026-12-07
Result: PASS

Objective:
Verify that Istio can inject a controlled delay into selected product-service requests without affecting normal requests or the existing stable/canary traffic split.

Configuration:
- Target: product-service VirtualService
- Test header: x-chaos-test: latency
- Configured artificial delay: 5 seconds
- Fault injection percentage: 100% of matching requests
- Stable destination weight: 90%
- Canary destination weight: 10%

Baseline test:
- HTTP status: 200
- Service version: stable
- Response time: 0.096 seconds

Fault-injection test:
- HTTP status: 200
- Service version: canary
- Response time: 5.016 seconds
- Observed additional latency: approximately 4.920 seconds

Recovery test:
After removing the temporary fault-injection rule, three requests carrying the same test header were executed:
- Request 1: HTTP 200, stable, 0.094 seconds
- Request 2: HTTP 200, canary, 0.008 seconds
- Request 3: HTTP 200, stable, 0.004 seconds

Conclusion:
The experiment demonstrated successful Istio fault injection. Matching requests experienced approximately five seconds of additional latency, while normal requests remained responsive. After removing the fault rule, requests carrying the test header returned to normal response times. The stable/canary routing weights were preserved throughout the experiment.


## Final Chaos Engineering Experiment 4: Controlled HTTP 503 Fault Injection

Date: 2026-12-07

Result: PASS

### Objective
Verify that Istio can inject controlled HTTP 503 errors for selected requests while allowing normal product-service traffic to continue.

### Configuration
- Target: product-service VirtualService
- Fault type: HTTP abort
- HTTP status: 503
- Fault percentage: 100%
- Matching request header: x-chaos-test: abort
- Normal traffic routing: 90% stable / 10% canary

### Results

| Test | HTTP Status | Response Time |
|---|---:|---:|
| Normal request during fault | 200 | 0.098 s |
| Chaos request with abort header | 503 | 0.005 s |
| Recovery request 1 | 200 | 0.095 s |
| Recovery request 2 | 200 | 0.004 s |
| Recovery request 3 | 200 | 0.005 s |

### Recovery and Validation
- Removed the temporary HTTP 503 fault rule.
- All three recovery requests returned HTTP 200.
- Confirmed the VirtualService returned to its normal 90% stable / 10% canary routing configuration.
- No temporary fault-injection rule remained active.

### Conclusion
The experiment successfully demonstrated controlled HTTP 503 fault injection through Istio. Normal requests remained successful while matching chaos requests received HTTP 503. Removing the fault configuration restored successful responses, demonstrating recovery without disrupting the normal traffic-splitting configuration.

## Final Chaos Engineering Experiment 5: Istio Resilience Policy Validation

Date: 2026-12-07

Result: PASS - Configuration Validation

### Objective
Inspect and validate the Istio circuit-breaker, connection-pool, outlier-detection, and mutual TLS policies configured for the stable and canary product services.

### Configuration Verified

Both product DestinationRules contain:

| Setting | Configured Value |
|---|---:|
| Maximum TCP connections | 20 |
| Maximum pending HTTP requests | 20 |
| Maximum requests per connection | 100 |
| Consecutive 5xx errors before ejection | 5 |
| Outlier detection interval | 10 seconds |
| Base ejection duration | 30 seconds |
| Maximum ejection percentage | 50% |
| TLS mode | ISTIO_MUTUAL |

### Validation Results

- Stable DestinationRule: product-service-mtls found and inspected.
- Canary DestinationRule: product-service-canary-mtls found and inspected.
- Envoy cluster discovery confirmed both product upstream clusters.
- Envoy cluster configuration showed 20 maximum connections and 20 maximum pending requests for both services.
- Ten normal requests from user-service to product-service returned HTTP 200.
- Both product endpoints were healthy during inspection.

### Limitations

The inspection did not demonstrate an actual circuit-breaker overflow or outlier endpoint ejection. The generic overflow counters remained zero, and product-specific overflow/ejection counters were not obtained through the queries used. Therefore, this experiment validates the deployed resilience configuration but does not claim successful activation of circuit breaking or outlier ejection under failure conditions.

### Conclusion

The stable and canary product services have matching Istio resilience policies, including connection-pool limits, outlier-detection settings, and mutual TLS. Normal service communication was successful during validation. Further controlled failure testing would be required to demonstrate actual endpoint ejection or circuit-breaker activation.


## Performance Benchmark 7: Istio Sidecar vs Non-Mesh Comparison

Date: 2026-12-07

Result: PASS - Comparative Benchmark Completed

### Objective

Compare Product Service request performance with its Istio sidecar enabled and disabled, using an identical benchmark client and workload.

### Methodology

- Target application: Product Service (`group07/product-service:latest`)
- Benchmark endpoint: `/metrics`
- Namespace: `group07`
- Benchmark client: existing `user-service` application container
- Requests per run: 500
- Concurrent workers: 20
- Warm-up requests: 20 per run
- Timeout: 15 seconds per request
- Number of runs: 2 per configuration
- Destination resource requests: 50m CPU and 128Mi memory
- Destination resource limits: 250m CPU and 256Mi memory
- Both configurations used the same application image, Kubernetes Service, endpoint, and benchmark script.
- Only the temporary benchmark deployment's Istio sidecar injection setting was changed.
- The existing production Product Service, canary deployment, and traffic-routing configuration were not modified.

The benchmark client remained the existing mesh-enabled user-service pod in both configurations. Therefore, this experiment compares the destination Product Service with and without its Istio sidecar; it is not a comparison of two completely mesh-free and mesh-enabled environments.

### Raw Results

| Metric | Mesh Run 1 | Mesh Run 2 | Non-Mesh Run 1 | Non-Mesh Run 2 |
|---|---:|---:|---:|---:|
| Requests | 500 | 500 | 500 | 500 |
| Successful | 500 | 500 | 500 | 500 |
| Failed | 0 | 0 | 0 | 0 |
| Total time | 4.468 s | 4.393 s | 4.608 s | 4.401 s |
| Throughput | 111.91 req/s | 113.81 req/s | 108.51 req/s | 113.60 req/s |
| Average latency | 175.63 ms | 172.68 ms | 181.62 ms | 173.38 ms |
| Median latency | 194.43 ms | 192.39 ms | 193.09 ms | 191.89 ms |
| P95 latency | 201.38 ms | 201.67 ms | 245.70 ms | 202.75 ms |

### Average Results

The following values are arithmetic means of the two runs for each configuration.

| Metric | Mesh Enabled | Mesh Disabled |
|---|---:|---:|
| Total requests | 1,000 | 1,000 |
| Successful requests | 1,000 | 1,000 |
| Failed requests | 0 | 0 |
| Average throughput | 112.86 req/s | 111.06 req/s |
| Average latency | 174.16 ms | 177.50 ms |
| Average of run medians | 193.41 ms | 192.49 ms |
| Average of run P95 values | 201.53 ms | 224.23 ms |

### Analysis

- Both configurations completed 1,000 requests with no failed requests.
- The mesh-enabled configuration recorded approximately 1.63% higher average throughput across the two runs.
- Its average latency was approximately 1.88% lower.
- The average of run-level median latencies was nearly identical.
- The non-mesh P95 average was higher, influenced by its first run's P95 latency of 245.70 ms. The second non-mesh run recorded 202.75 ms, close to the mesh measurements.

These results do not establish that Istio improves performance. The small differences may reflect normal benchmark variation, workload conditions, or run-to-run variability.

### Limitations

- Only two runs were performed per configuration.
- The configurations were tested sequentially rather than in randomized or alternating order.
- The benchmark client retained its Istio sidecar in both configurations.
- The `/metrics` endpoint was used, so the results represent this particular HTTP workload rather than full application transactions.
- CPU and memory consumption were not measured during the individual benchmark runs.
- The reported average P95 is the arithmetic mean of two run-level P95 values, not a percentile calculated from all 1,000 individual request measurements.
- The experiment was performed in a single-node Kind cluster, so results may differ in a production multi-node environment.

### Conclusion

The experiment successfully completed a controlled comparison of the Product Service with and without its destination Istio sidecar. Both configurations achieved 100% successful requests in the recorded runs, with broadly comparable throughput and latency. The measurements do not demonstrate a significant performance advantage for either configuration. More repetitions and resource measurements would be needed for a stronger performance conclusion.

## Performance Benchmark 8: Kubernetes CPU and Memory Resource Monitoring

**Date:** 2026-12-07
**Result:** PASS - Metrics Server Operational

### Objective
Enable Kubernetes resource monitoring and collect CPU and memory usage measurements for the project workloads.

### Metrics Server Installation
- Installed Kubernetes Metrics Server v0.9.1.
- Configured kubelet address preference to InternalIP and Hostname.
- Enabled kubelet insecure TLS verification for the local Kind testing environment.
- Kubernetes Metrics API reported Available=True.
- `kubectl top nodes` and `kubectl top pods` returned resource measurements successfully.

### Kind Node Resource Snapshot

| Resource | Usage | Utilization |
|---|---:|---:|
| CPU | 494m | 3% |
| Memory | 4056 MiB | 52% |

### Application Container Resource Snapshot

| Service | CPU | Memory |
|---|---:|---:|
| User Service | 14m | 60 MiB |
| Product Service (Stable) | 14m | 60 MiB |
| Product Service (Canary) | 14m | 58 MiB |
| Order Service | 15m | 71 MiB |
| Notification Service | 15m | 61 MiB |

### Infrastructure Resource Snapshot

| Component | CPU | Memory |
|---|---:|---:|
| APISIX | 10m | 379 MiB |
| MongoDB | 67m | 107 MiB |
| Redis | 4m | 7 MiB |
| Prometheus | 1m | 31 MiB |
| Grafana | 9m | 77 MiB |
| SkyWalking OAP | 28m | 714 MiB |
| SkyWalking BanyanDB | 5m | 466 MiB |
| SkyWalking UI | 1m | 97 MiB |

### Analysis
- The Kind node was using 3% CPU and 52% memory at the time of measurement.
- The five application containers each used between 14m and 15m CPU.
- Application container memory usage ranged from 58 MiB to 71 MiB.
- SkyWalking OAP was the largest listed infrastructure memory consumer at 714 MiB.
- Istio sidecar resource consumption was also visible through container-level measurements.

### Limitations
- These readings represent a single point-in-time snapshot, not long-term averages or peak utilization.
- The measurements were collected in a single-node Kind development environment.
- Metrics Server uses insecure kubelet TLS verification in this local testing setup; this configuration is not recommended for production.
- Resource usage may vary with workload, traffic, and background activity.

### Conclusion
Kubernetes Metrics Server was successfully deployed and the Metrics API became available. Node-level and container-level CPU and memory measurements were collected successfully, extending the project's observability capabilities beyond Prometheus application metrics.
