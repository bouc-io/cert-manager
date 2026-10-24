# Cert-manager & Certificates

## Prerequisites

```shell
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

This repo carries no values files. The chart settings are inline in the Flux HelmRelease
(`clusters/base/infrastructure/fluxcd-cert-manager.yaml`); the manual commands below mirror them.

## Local

```shell
helm upgrade -install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set installCRDs=true
```

Before requesting certificates you need a CA resource, Issuer or ClusterIssuer, to sign the CSRs.
This repo uses a ClusterIssuer:

```shell
kubectl apply -f issuers/local/local.clusterissuer.yaml
kubectl apply -f certificates/local/local.certificate.yaml
```

Verify:

```shell
kubectl get clusterissuer
kubectl get certificate -n istio-system
```

## Sandbox

```shell
helm upgrade -install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set installCRDs=true --kube-context $BOUCIO_CLSTR_FULLNAME
kubectl apply -f issuers/sandbox/sandbox.clusterissuer-prod.yaml --context $BOUCIO_CLSTR_FULLNAME
kubectl apply -f certificates/sandbox/sandbox.certificate-prod.yaml --context $BOUCIO_CLSTR_FULLNAME
```

`BOUCIO_CLSTR_FULLNAME` is the kubeconfig context name of the sandbox cluster.

## FluxCD GitOps

This repository is consumed by FluxCD to manage both ClusterIssuers and Certificates in a GitOps workflow. The Flux repo includes this repo as a Git submodule and reconciles the subpaths per environment.

- Repo structure for GitOps. There are no `kustomization.yaml` files: Flux generates one per
  directory, so a manifest is picked up simply by living in the right path.
  - `issuers/local/local.clusterissuer.yaml` — local self-signed issuer.
  - `issuers/sandbox/sandbox.clusterissuer-prod.yaml` — sandbox ACME issuer.
  - `certificates/local/local.certificate.yaml` — Certificate for the local ingress gateway (namespace `istio-system`).
  - `certificates/sandbox/sandbox.certificate-prod.yaml` — Certificate for the sandbox ingress gateway (namespace `istio-system`).

- How Flux consumes this repo
  - The Flux Git repo adds this repository as a Git submodule and enables `recurseSubmodules: true` on its `GitRepository` source.
  - Flux defines Kustomizations per environment that point to the submodule paths:
    - Issuers (local): `./clusters/components/cert-manager/issuers/local`
    - Issuers (sandbox): `./clusters/components/cert-manager/issuers/sandbox`
    - Certificates (local): `./clusters/components/cert-manager/certificates/local`
    - Certificates (sandbox): `./clusters/components/cert-manager/certificates/sandbox`
  - Issuers Kustomizations set `dependsOn` the environment’s infra Kustomization (which installs cert‑manager via Helm and Istio) and use `wait: true`, `prune: true`, and a `timeout`.
  - Certificates Kustomizations set `dependsOn` both infra and issuers to ensure controllers and CRDs exist and issuers are ready before requesting certs.
  - Health checks typically include `HelmRelease/cert-manager` in namespace `cert-manager`. If you use ACME HTTP01 with `ingress.class: istio`, you may also add Istio controller health checks.

- Certificates conventions
  - Place Certificates in `istio-system` so the ingress gateway can mount TLS Secrets without cross‑namespace writes.
  - Use stable `spec.secretName` values and reference them from the Gateway’s `credentialName` (or SDS).
  - Local issuer example: `issuerRef.name: selfsigned-cluster-issuer`.
  - Sandbox issuers: `issuerRef.name: letsencrypt-staging` and `letsencrypt-prod`.
  - `spec.dnsNames` should list the exact hosts routed by your VirtualServices; wildcards can reduce churn.

- Reconcile order (example)
  - `config` → `infra` (cert‑manager + Istio) → `cert-issuers` → `cert-certificates` → `apps`.

- Local validation without touching the cluster
  - Server‑side dry run (requires CRDs on the cluster):
    - `kubectl apply --server-side --dry-run=server -f issuers/local`
    - `kubectl apply --server-side --dry-run=server -f certificates/local`

- In‑cluster checks (after Flux applies)
  - Issuers: `kubectl get clusterissuer`
  - Certificates: `kubectl get certificate -n istio-system` (check `READY=True`)
  - ACME flow: `kubectl get challenges,orders -A`

- Operating model
  - Changes to issuer/certificate manifests are made in this repo. Promotion happens when the Flux repo updates its submodule pointer to the desired commit (or tracks a branch).
  - For HTTP01 using `ingress.class: istio`, ensure DNS points to the Istio ingress and port 80 is routed to the gateway.
  - If moving to DNS01, store provider credentials via SOPS or ExternalSecrets and reference them in the issuer manifests.


## References

Refer to:
- https://medium.com/flant-com/cert-manager-lets-encrypt-ssl-certs-for-kubernetes-7642e463bbce
- https://cert-manager.io/docs/configuration/acme/http01/
- https://cert-manager.io/docs/configuration/acme/
- https://letsencrypt.org/docs/challenge-types/#http-01-challenge
- https://cert-manager.io/docs/tutorials/acme/http-validation/
- https://cert-manager.io/docs/installation/kubernetes/#installing-with-helm
- https://github.com/jetstack/google-cas-issuer
- https://cert-manager.io/docs/faq/acme/
- https://cert-manager.io/docs/concepts/issuer/
- https://tech.paulcz.net/blog/creating-self-signed-certs-on-kubernetes/
- https://youtu.be/SiLlYU5Ai1Y
- https://istio.io/latest/docs/ops/integrations/certmanager/#istio-gateway
- https://github.com/istio/istio/issues/27643#issuecomment-1588249182

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
