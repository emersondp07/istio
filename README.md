# Istio study lab

Local k3d cluster used to experiment with Istio traffic management (weighted
routing between two `nginx` versions via `DestinationRule` / `VirtualService`).

See [ISTIO.md](ISTIO.md) for an explanation of the concepts and resources
used (VirtualService, DestinationRule, consistent hash load balancing, fault
injection).

## Prerequisites

- Docker (running, with enough resources for 1 server + 2 agents)
- `kubectl`
- `k3d` (v5.9.0 used here)
- `curl`

## 1. Install k3d

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

## 2. Create the cluster

Creates 1 server + 2 agents, and maps host port `8000` to the load
balancer's NodePort `30000` (used by the `nginx-service` Service below).

```bash
k3d cluster create -p "8000:30000@loadbalancer" --agents 2
kubectl config use-context k3d-k3s-default
```

## 3. Install Istio

Download Istio (this lab used `1.30.2`) and add `istioctl` to your `PATH`:

```bash
curl -L https://istio.io/downloadIstio | sh -
export PATH=$HOME/istio-1.30.2/bin:$PATH   # add to ~/.zshrc to persist
```

Install the control plane (default profile: istiod + ingress gateway):

```bash
istioctl install
```

Enable sidecar auto-injection on the `default` namespace:

```bash
kubectl label namespace default istio-injection=enabled
```

## 4. Install observability addons

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/kiali.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/jaeger.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/grafana.yaml
```

Wait for everything in `istio-system` to be ready:

```bash
kubectl wait --for=condition=Ready pod --all -n istio-system --timeout=120s
```

## 5. Deploy the sample app and traffic rules

`deployment.yaml` deploys two versions (`A`/`B`) of `wesleywillians/nginx-ab`
behind a single `nginx-service` LoadBalancer Service. `dr.yaml` declares the
`v1`/`v2` subsets and `vs.yaml` splits traffic 90/10 between them.

```bash
kubectl apply -f deployment.yaml
kubectl apply -f dr.yaml
kubectl apply -f vs.yaml
```

## 6. Load test / verify

```bash
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/httpbin/sample-client/fortio-deploy.yaml
kubectl exec "$FORTIO_POD" -c fortio -- fortio load -c 2 -qps 0 -t 20s -timeout 8s -loglevel Warning http://nginx-service:8000
```

## 7. Open dashboards

```bash
istioctl dashboard kiali
istioctl dashboard grafana
istioctl dashboard jaeger
```

## Troubleshooting

**`istioctl dashboard kiali` fails with `proxy error ... dialing <node-ip>:10250, code 502: 502 Bad Gateway`**

Seen after the WSL2/Docker host sleeps or restarts: the k3d containers come
back up with the same IPs, but the Docker bridge network keeps stale
routing/ARP state from before the restart, so the API server's connection to
a node's kubelet gets misrouted to the wrong container. Confirm by comparing
the TLS certificate the apiserver actually reaches against the node you
asked for:

```bash
kubectl get --raw "/api/v1/nodes/k3d-k3s-default-server-0/proxy/healthz"
# x509 error naming a different node IP than the one requested = confirmed
```

Fix — restart the cluster to get fresh network interfaces, then wait for
pods to reschedule:

```bash
k3d cluster stop k3s-default
k3d cluster start k3s-default
kubectl wait --for=condition=Ready node --all --timeout=90s
kubectl wait --for=condition=Ready pod --all -n istio-system --timeout=120s
```
