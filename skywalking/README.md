# SkyWalking and BanyanDB

This directory contains the local Kind deployment values for Apache SkyWalking.

## Pinned compatibility set

| Component | Version |
|---|---:|
| SkyWalking Helm chart | 5.0.0 |
| OAP | 11.0.0 |
| Horizon UI | horizon-1.0.0 |
| BanyanDB chart dependency | 0.7.0 (pulled by chart 5.0.0) |
| BanyanDB server | 0.11.0 |

OAP 11.0.0 accepts BanyanDB server API 0.11, so use BanyanDB 0.11.x. Do not pair it with BanyanDB 0.10.x.

## Design decisions

- Install release `skywalking` into namespace `group07`, alongside the applications.
- Use BanyanDB standalone mode for this single-node Kind environment.
- Disable Elasticsearch; it is not part of this project architecture.
- Keep OAP gRPC collector on TCP 11800, REST on 12800, and OAP 11 admin on 17128.
- Keep Horizon UI as an internal ClusterIP service; access it with a local port-forward.
- Use legacy chart labels so the existing `skywalking-agent-egress` NetworkPolicy selector (`app=skywalking, release=skywalking, component=oap`) continues to match OAP pods.
- OAP Java heap is capped at 1 GiB to fit the lab PC. Resource requests/limits are explicit.

## Install / validate on the lab PC

From the repository root:

```bash
helm show values oci://registry-1.docker.io/apache/skywalking-helm --version 5.0.0 >/tmp/skywalking-chart-defaults.yaml

helm template skywalking oci://registry-1.docker.io/apache/skywalking-helm \
  --version 5.0.0 \
  --namespace group07 \
  --values skywalking/values.yaml \
  > /tmp/skywalking-rendered.yaml

kubectl apply --dry-run=server -f /tmp/skywalking-rendered.yaml
```

Review the rendered resources before installing. Then install:

```bash
helm upgrade --install skywalking \
  oci://registry-1.docker.io/apache/skywalking-helm \
  --version 5.0.0 \
  --namespace group07 \
  --values skywalking/values.yaml \
  --wait --timeout 10m
```

## Verification

```bash
helm list -n group07
kubectl get pods,svc,pvc -n group07 | grep -Ei 'skywalking|banyandb|horizon'
kubectl get networkpolicy skywalking-agent-egress -n group07 -o yaml
```

Check the OAP logs and BanyanDB readiness before generating application traffic. Verify that BanyanDB schema/group initialization completed successfully; do not assume an OAP pod being Ready proves that records are being stored.

Port-forward Horizon UI (in a dedicated terminal):

```bash
kubectl port-forward -n group07 svc/skywalking-skywalking-helm-ui 8080:80
```

Then open `http://127.0.0.1:8080`.

> Service names must be confirmed against the rendered chart output before using the port-forward command. Do not expose the UI publicly for this local lab.

## Important

The values are for a local single-node Kind lab, not production. Persistent storage sizing, resource pressure, and BanyanDB group initialization must be verified on the actual cluster. No application images are rebuilt by installing this Helm release.
