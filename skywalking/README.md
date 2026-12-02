# SkyWalking and BanyanDB

This directory contains Helm values and deployment notes for the local Kind cluster.

## Pinned compatibility set

| Component | Version |
|---|---:|
| SkyWalking Helm chart | 5.0.0 |
| OAP | 11.0.0 |
| Horizon UI | horizon-1.0.0 |
| BanyanDB chart dependency | 0.7.0 |
| BanyanDB server | 0.11.0 |

OAP 11.0.0 supports BanyanDB 0.11.x. Keep this version pairing; OAP 11.0.0 is not compatible with BanyanDB 0.10.x.

## Design

- Helm release: `skywalking`
- Namespace: `group07`
- Storage: BanyanDB standalone (one StatefulSet, suitable for a small evaluation cluster)
- Elasticsearch: disabled
- OAP collector gRPC: TCP 11800
- OAP REST: TCP 12800
- OAP admin REST: TCP 17128
- BanyanDB gRPC / HTTP: TCP 17912 / 17913 (chart subchart defaults)
- Horizon UI: internal ClusterIP; use port-forward for local access
- OAP replicas: 1
- OAP Java heap: 1 GiB maximum

The OAP chart templates label its pods with `app=skywalking`, `release=skywalking`, and `component=oap`. This matches the existing `skywalking-agent-egress` NetworkPolicy selector in `kubernetes/base/network-policies.yaml`.

## Before installation

The project namespace already has Istio injection enabled. The chart's OAP init Job and UI are not application workloads and should not receive Envoy injection. Inspect rendered manifests and ensure chart-generated pods/Jobs have injection disabled before installation; do not change namespace-wide injection just for this release.

From the repository root, inspect chart defaults and render:

```bash
helm show values oci://registry-1.docker.io/apache/skywalking-helm --version 5.0.0 >/tmp/skywalking-chart-defaults.yaml

helm template skywalking oci://registry-1.docker.io/apache/skywalking-helm \
  --version 5.0.0 \
  --namespace group07 \
  --values skywalking/values.yaml \
  > /tmp/skywalking-rendered.yaml
```

Review the output, especially OAP labels and service names, BanyanDB StatefulSet/services/PVC, OAP init Job, injection settings, and resource requests/limits.

Then validate against the API server:

```bash
kubectl apply --dry-run=server -f /tmp/skywalking-rendered.yaml
```

## Install

Only after reviewing the rendered manifests:

```bash
helm upgrade --install skywalking \
  oci://registry-1.docker.io/apache/skywalking-helm \
  --version 5.0.0 \
  --namespace group07 \
  --values skywalking/values.yaml \
  --wait --timeout 10m
```

The chart is distributed as an OCI artifact; do not run `helm repo add` for it.

## Verify

```bash
helm list -n group07
kubectl get pods,svc,pvc,jobs -n group07 | grep -Ei 'skywalking|banyandb|horizon'
kubectl logs -n group07 -l app=skywalking,release=skywalking,component=oap --tail=100
kubectl get networkpolicy skywalking-agent-egress -n group07 -o yaml
```

Do not treat pod readiness alone as proof that tracing storage works. Confirm the OAP init Job completes, BanyanDB is healthy, and OAP logs show successful storage initialization without repeated missing-group errors. Then generate test traffic and verify traces in Horizon.

The chart 5.0.0 uses a separate OAP init Job to initialize storage; keep that lifecycle intact unless logs demonstrate a specific problem.

## Horizon UI

Find the actual UI Service name from `kubectl get svc -n group07`, then port-forward it using the service name shown by the rendered chart:

```bash
kubectl port-forward -n group07 svc/skywalking-ui 8080:80
```

Open `http://127.0.0.1:8080`. Horizon 1.0.0 does not provide a default login; configure a local user before relying on authenticated UI access. Do not expose the UI publicly for this local lab.

## Notes

- This is a local evaluation configuration, not a production deployment.
- Verify the StorageClass and PVC binding before considering the installation complete.
- Installing the collector does not require rebuilding the existing application images.
- If chart rendering or server-side dry-run fails, stop and inspect the error rather than applying partial resources.
