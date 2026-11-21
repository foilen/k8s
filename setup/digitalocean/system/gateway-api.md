# Description

Gateway API-native ingress using **Envoy Gateway** (CNCF) and the **Gateway API** CRDs.

- Envoy Gateway docs: https://gateway.envoyproxy.io/
- Gateway API docs: https://gateway-api.sigs.k8s.io/

On DigitalOcean, the Envoy proxy Service is a DO LoadBalancer (see `deployment/system/gateway-api.yaml`).

# Prerequisite: cert-manager gateway-shim

cert-manager creates one `Certificate` per HTTPS listener of the Gateway (secrets `cert-<host>` in
`envoy-gateway-system`) only if its `gateway-shim` controller is enabled. In cert-manager v1.19.1 it is
OFF unless both flags are set on the controller. Add to `deployment/system/cert-manager.yaml`
(container `cert-manager-controller` args):

```yaml
- --enable-gateway-api
- --feature-gates=ExperimentalGatewayAPISupport=true
```

**Order matters**: apply `envoy-gateway.yaml` (Gateway API CRDs) FIRST, then apply `cert-manager.yaml`
and `kubectl -n cert-manager rollout restart deployment/cert-manager`. With the flag set but the
Gateway API CRDs missing, cert-manager crash-loops ("the Gateway API CRDs do not seem to be present,
but ExperimentalGatewayAPISupport is set to true"). Check the logs: `gateway-shim` must appear under
"enabled controllers", not "skipping disabled controller".

# Install

Check the latest version:
- Go on https://github.com/envoyproxy/gateway/releases
- Check the latest tags

```
CLUSTER_NAME=my-cluster

./use.sh $CLUSTER_NAME

VERSION=1.10.0   # needs Kubernetes >= 1.31; on <= 1.30 use 1.9.4 (see k3s doc)
wget -O deployment/system/envoy-gateway.yaml https://github.com/envoyproxy/gateway/releases/download/v$VERSION/install.yaml

# server-side apply is REQUIRED for this file: the CRDs are too large for the
# kubectl.kubernetes.io/last-applied-configuration annotation and plain `kubectl apply` fails with
# "Too long: must have at most 262144 bytes". (k8s_apply_and_add.sh uses plain apply - do this one manually.)
kubectl apply --server-side --force-conflicts -f deployment/system/envoy-gateway.yaml
k8s_apply_and_add.sh deployment/system/gateway-api.yaml

kubectl -n envoy-gateway-system wait --for=condition=Available deployment/envoy-gateway --timeout=300s
kubectl get gateway main -n envoy-gateway-system   # wait until status Programmed=True / Accepted
```

- `deployment/system/envoy-gateway.yaml` is the full upstream `install.yaml`: Gateway API CRDs
  (standard channel, v1.7.0) + Envoy Gateway CRDs + the controller in namespace `envoy-gateway-system`.
- `deployment/system/gateway-api.yaml` contains:
  - `EnvoyProxy envoy-proxy-config` with the DigitalOcean Service config: `type: LoadBalancer` with
    annotations `service.beta.kubernetes.io/do-loadbalancer-enable-proxy-protocol: "true"`,
    `service.beta.kubernetes.io/do-loadbalancer-hostname: "<cluster LB hostname>"` and
    `service.beta.kubernetes.io/do-loadbalancer-type: "REGIONAL"` (see quirks below)
  - `GatewayClass eg` (controllerName `gateway.envoyproxy.io/gatewayclass-controller`)
  - `Gateway main` in `envoy-gateway-system`: one HTTP listener `:80` (redirects to HTTPS) and one
    HTTPS listener `:443` per hostname, each terminating TLS with a cert issued by cert-manager
    into `envoy-gateway-system` (the Gateway carries the `cert-manager.io/cluster-issuer` annotation,
    secret name `cert-<host>`). Listeners allow HTTPRoutes from all namespaces.
  - `ClientTrafficPolicy lb-proxy-protocol` targeting Gateway `main` with `proxyProtocol: {}` (see quirks)

# DigitalOcean quirks

- **`do-loadbalancer-type: "REGIONAL"` is required.** Without it the DO CCM defaults the proxy Service
  to `REGIONAL_NETWORK` (VPC-native), which is NOT reachable from the public internet even though the
  Gateway reports Programmed=True. EG does not patch the annotation onto an already-created proxy
  Service: if you change it, delete the `envoy-...` Service and let EG recreate it (the CCM then
  replaces the LB - new public IP, so the DNS A records must be updated again).
- The proxy Service `status.loadBalancer` only ever shows the `do-loadbalancer-hostname`, never the IP.
  Read the external IP from the DO console / API of the account that owns the cluster (it may differ
  from the account holding the DNS tokens).
- **PROXY protocol**: the DO LB sends PROXY protocol to the backend (the
  `do-loadbalancer-enable-proxy-protocol` annotation). Envoy must interpret it or every TLS handshake
  fails with `filter_chain_not_found` - that is what the `ClientTrafficPolicy ... proxyProtocol: {}`
  on Gateway `main` is for.
- **Let's Encrypt solver**: DNS-01 (DigitalOcean) with Secret `lets-encrypt-do-dns` (key `access-token`)
  in the `cert-manager` namespace works only if the DNS zone is managed by the DigitalOcean account
  that owns the token. If the zone lives elsewhere, keep HTTP-01 via the gateway-shim instead:
  `http01.gatewayHTTPRoute` with `parentRefs` -> Gateway `main` in `envoy-gateway-system`
  (in `deployment/system/cert-letsencrypt.yaml`).

# Update version

Same as install: re-download `install.yaml` for the new `VERSION`, apply it with
`kubectl apply --server-side --force-conflicts`, then `k8s_apply_and_add.sh deployment/system/gateway-api.yaml`.

- The Gateway API CRDs are bundled in the Envoy Gateway `install.yaml` (standard channel) - nothing extra to update.
- Version floor: EG v1.10.x CRDs use CEL functions and need Kubernetes >= 1.31. On Kubernetes <= 1.30
  use EG v1.9.4 (on 1.30 the experimental `tlsroutes`/`xbackends` CRDs fail to install - they are
  unused, ignore those two errors).
- Workload `HTTPRoute`s use the stable `gateway.networking.k8s.io/v1` API - no changes needed.
- In workload files: target `BackendTrafficPolicy` at the **HTTPRoute**, not at a Service, and cap
  `requestBuffer.limit` at `4294967295` (~4Gi-1, uint32 max - larger values are rejected and the route
  then returns 500).
