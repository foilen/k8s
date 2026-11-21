# Description

Gateway API-native ingress using **Envoy Gateway** (CNCF) and the **Gateway API** CRDs.

- Envoy Gateway docs: https://gateway.envoyproxy.io/
- Gateway API docs: https://gateway-api.sigs.k8s.io/

On k3s, the Envoy proxy Service is a plain `type: LoadBalancer` served by k3s ServiceLB (klipper-lb),
which binds host ports 80/443.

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

VERSION=1.9.4   # k3s here runs Kubernetes 1.30 (v1.30.3+k3s1, see k3s.md); EG v1.10.x needs k8s >= 1.31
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
  - `EnvoyProxy envoy-proxy-config` with `envoyService: {type: LoadBalancer}` (k3s ServiceLB / klipper-lb)
  - `GatewayClass eg` (controllerName `gateway.envoyproxy.io/gatewayclass-controller`)
  - `Gateway main` in `envoy-gateway-system`: one HTTP listener `:80` (redirects to HTTPS) and one
    HTTPS listener `:443` per hostname, each terminating TLS with a cert issued by cert-manager
    into `envoy-gateway-system` (the Gateway carries the `cert-manager.io/cluster-issuer` annotation,
    secret name `cert-<host>`). Listeners allow HTTPRoutes from all namespaces.

# k3s quirks

- **Version floor**: k3s is pinned to `v1.30.3+k3s1` (Kubernetes 1.30) in `k3s.md`, so use
  **EG v1.9.4**, not v1.10.x (v1.10.x CRDs use CEL functions that need Kubernetes >= 1.31). On
  Kubernetes 1.30 the experimental `tlsroutes`/`xbackends` CRDs fail to install (CEL) - they are
  unused, ignore those two errors.
- No PROXY protocol on klipper-lb: no `ClientTrafficPolicy` needed (unlike DO/OVH).
- **EG v1.9.4 API differences** (matter when writing workload files):
  - `BackendTrafficPolicy.targetRefs` only accepts `gateway.networking.k8s.io` kinds - target the
    **HTTPRoute**, not a `Service`.
  - `requestBuffer.limit` is capped at `4294967295` (~4Gi-1, uint32 max) - cap bigger upload limits
    to that value (a bigger value is rejected and the route then returns 500).
  - `BackendTLSPolicy.spec.validation` is a single object (not a list) and `hostname` is required.
- **EG `Backend` resources** (e.g. an HTTPS backend with a self-signed cert, via
  `tls.insecureSkipVerify: true`): require `extensionApis.enableBackend: true` in the
  `envoy-gateway-config` ConfigMap (in `envoy-gateway.yaml`) plus a controller restart
  (`kubectl -n envoy-gateway-system rollout restart deployment/envoy-gateway`).

# Cert-manager

cert-manager issues one Certificate per HTTPS listener of the Gateway (secrets `cert-<host>` in
`envoy-gateway-system`). The k3s cluster's ClusterIssuer uses DNS-01 (DigitalOcean) with Secret
`lets-encrypt-do-dns` in the `cert-manager` namespace.

# Update version

Same as install: re-download `install.yaml` for the new `VERSION`, apply it with
`kubectl apply --server-side --force-conflicts`, then `k8s_apply_and_add.sh deployment/system/gateway-api.yaml`.

- The Gateway API CRDs are bundled in the Envoy Gateway `install.yaml` (standard channel) - nothing extra to update.
- Stay on EG v1.9.x while the cluster runs Kubernetes <= 1.30; move to v1.10.x only after upgrading k3s
  to a Kubernetes >= 1.31 release.
- Workload `HTTPRoute`s use the stable `gateway.networking.k8s.io/v1` API - no changes needed.
