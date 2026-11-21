# Description

The cert manager is used to get certificates from Let's Encrypt.

Some documentation:

- https://cert-manager.io/docs/tutorials/acme/dns-validation/
- https://cert-manager.io/docs/tutorials/acme/http-validation/

# Install

Check the latest version:

- Go on https://github.com/cert-manager/cert-manager/tags
- Check the latest tags

```
CLUSTER_NAME=my-cluster

./use.sh $CLUSTER_NAME

VERSION=v1.19.1
wget -O deployment/system/cert-manager.yaml https://github.com/cert-manager/cert-manager/releases/download/$VERSION/cert-manager.yaml

k8s_apply_and_add.sh deployment/system/cert-manager.yaml
```

# Enable the gateway-shim (required for Gateway API certificates)

The Gateway annotation `cert-manager.io/cluster-issuer` only works if the `gateway-shim` controller is
enabled. In v1.19.1 it is OFF unless both flags are set on the controller. Add to the
`cert-manager-controller` container args in `deployment/system/cert-manager.yaml`:

```yaml
- --enable-gateway-api
- --feature-gates=ExperimentalGatewayAPISupport=true
```

```
k8s_apply_and_add.sh deployment/system/cert-manager.yaml
kubectl -n cert-manager rollout restart deployment/cert-manager
```

Order matters: install the Gateway API CRDs first (see `system/gateway-api.md` in your provider
folder), otherwise cert-manager crash-loops with "the Gateway API CRDs do not seem to be present,
but ExperimentalGatewayAPISupport is set to true". Check the logs: `gateway-shim` must appear under
"enabled controllers".

# Setup for DNS via Digital Ocean

```
cat > deployment/system/cert-letsencrypt.yaml <<EOF
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-digitalocean-dns-issuer
spec:
  acme:
    # The ACME server URL
    server: https://acme-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: admin@foilen.com
    # Name of a secret used to store the ACME account private key
    privateKeySecretRef:
      name: letsencrypt-digitalocean-dns-issuer
    solvers:
    # An empty 'selector' means that this solver matches all domains
    - selector: {}
      dns01:
        digitalocean:
          tokenSecretRef:
            name: lets-encrypt-do-dns
            key: access-token
EOF

cat > secrets/cert-manager_lets-encrypt-do-dns.yaml <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager

---
apiVersion: v1
kind: Secret
metadata:
  name: lets-encrypt-do-dns
  namespace: cert-manager
stringData:
  access-token: xxxxxxxxxxxx
EOF

k8s_apply_and_add.sh deployment/system/cert-letsencrypt.yaml
k8s_apply_and_add.sh secrets/cert-manager_lets-encrypt-do-dns.yaml
```

DNS-01 with the DigitalOcean provider only works for zones managed by the DigitalOcean account that
owns the token. For zones hosted elsewhere, use HTTP-01 via the gateway-shim instead:

```yaml
    solvers:
    - selector: {}
      http01:
        gatewayHTTPRoute:
          parentRefs:
          - group: gateway.networking.k8s.io
            kind: Gateway
            name: main
            namespace: envoy-gateway-system
```

Then, on the `Gateway`, add the annotation:

```
cert-manager.io/cluster-issuer: letsencrypt-digitalocean-dns-issuer
```

cert-manager then creates one `Certificate` per HTTPS listener in the Gateway's namespace (secret
`cert-<host>`).

# Update version

Just do like in the install section. That will update the yaml file and apply it.
