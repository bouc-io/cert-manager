# cert-manager and certificates

cert-manager issues the TLS certificate the Istio ingress gateway serves. This repo holds the
ClusterIssuers and the Certificates; the cert-manager chart itself is installed by FluxCD.

## Prerequisites

```shell
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

This repo carries no values files. The chart settings are inline in the Flux HelmRelease
(`clusters/base/infrastructure/fluxcd-cert-manager.yaml`); the manual commands below mirror them.

## Local

```shell
helm upgrade --install cert-manager jetstack/cert-manager --namespace cert-manager \
  --create-namespace --set installCRDs=true
```

Certificates need an issuer to sign them. Local uses a self-signed ClusterIssuer. The Certificate
lists its hosts as `${CLUSTER_DOMAIN}` placeholders, which Flux substitutes on the cluster, so a
manual apply has to substitute them first:

```shell
kubectl apply -f issuers/local/local.clusterissuer.yaml
CLUSTER_DOMAIN=<your-domain> envsubst < certificates/local/local.certificate.yaml | kubectl apply -f -
```

Verify:

```shell
kubectl get clusterissuer
kubectl get certificate -n istio-system   # READY=True
```

## Sandbox

Same steps against the sandbox context (`BOUCIO_CLSTR_FULLNAME` is its kubeconfig context name),
with the Let's Encrypt issuer:

```shell
helm upgrade --install cert-manager jetstack/cert-manager --namespace cert-manager \
  --create-namespace --set installCRDs=true --kube-context $BOUCIO_CLSTR_FULLNAME
kubectl apply -f issuers/sandbox/sandbox.clusterissuer-prod.yaml --context $BOUCIO_CLSTR_FULLNAME
CLUSTER_DOMAIN=<your-domain> envsubst < certificates/sandbox/sandbox.certificate-prod.yaml \
  | kubectl apply -f - --context $BOUCIO_CLSTR_FULLNAME
```

The ACME flow is visible with `kubectl get challenges,orders -A`.

## Layout

There are no `kustomization.yaml` files: Flux generates one per directory, so a manifest is picked
up simply by living in the right path.

| Path | Content |
|---|---|
| `issuers/local/` | `selfsigned-cluster-issuer` |
| `issuers/sandbox/` | `letsencrypt-prod` (ACME, HTTP-01 through the Istio ingress class) |
| `certificates/local/` | The local gateway certificate, Secret `bouc-local-tls-secret` |
| `certificates/sandbox/` | The sandbox gateway certificate, Secret `bouc-io-tls-secret` |

Certificates live in `istio-system`, so the ingress gateway mounts their Secret (the Gateway's
`credentialName`) without a cross-namespace write. `dnsNames` must list the hosts the gateway
serves; add a host here when you add one to the gateway.

## FluxCD GitOps

The Flux repo pulls this repo in as the `clusters/components/cert-manager` submodule and
reconciles it with two Kustomizations per environment, in this order:

1. `<env>-infra` installs cert-manager (HelmRelease `cert-manager`) along with Istio.
2. `<env>-cert-issuers` applies `issuers/<env>`, depends on `<env>-infra`, and waits for the
   cert-manager HelmRelease.
3. `<env>-cert-certificates` applies `certificates/<env>` with `${CLUSTER_DOMAIN}` substitution,
   and depends on both of the above.

A change to an issuer or certificate is made here; it reaches the cluster when the Flux repo moves
its submodule pointer. For HTTP-01, DNS must point at the Istio ingress and port 80 must reach the
gateway. Moving to DNS-01 would need provider credentials, delivered through External Secrets.

## References

- https://cert-manager.io/docs/configuration/acme/http01/
- https://cert-manager.io/docs/configuration/acme/
- https://cert-manager.io/docs/concepts/issuer/
- https://cert-manager.io/docs/faq/acme/
- https://letsencrypt.org/docs/challenge-types/#http-01-challenge
- https://istio.io/latest/docs/ops/integrations/certmanager/#istio-gateway
- https://github.com/istio/istio/issues/27643#issuecomment-1588249182

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
