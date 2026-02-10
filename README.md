# trustflow-core

Cluster bootstrap + security tooling for TrustFlow:

- Argo CD UI extension (TrustFlow panel)
- TrustFlow verifier service (`/verify`, `/vulns`, `/vulns/details`)
- Kyverno admission policies
- Trivy Operator pinning + helper scripts

## Repo layout

- `hack/`
  - `kind-up.sh`: bootstrap a local kind cluster with Argo CD, Trivy Operator, Kyverno policies, verifier, and a TrustFlow Argo CD app
  - `kind-down.sh`: delete the kind cluster
- `argocd/`
  - `argocd-server-extensions-values.yaml`: Helm values enabling Argo CD extensions + the TrustFlow extension installer
  - `argocd-proxy-extension.yaml`: enables the Argo CD proxy extension and wires the `trustflow` backend to `trustflow-verifier`
  - `trustflow-verifier.yaml`: verifier Deployment/Service (backend for the extension)
  - `trustflow-app.yaml`: Argo CD Application for TrustFlow env overlays
- `policies/kyverno/`: ClusterPolicies enforcing digest pinning + keyless signature/SBOM requirements
- `trivy/`: Trivy Operator values + pinning
- `scripts/`: small helpers (image extraction/verification)

## Quickstart (kind)

Prereqs:

- `kind`
- `kubectl`
- `helm`

Bring up the cluster (defaults to `dev` env overlay):

```bash
cd trustflow-core
./hack/kind-up.sh dev
```

Tear down:

```bash
cd trustflow-core
./hack/kind-down.sh
```

## Argo CD extension backend wiring

The UI extension talks to the verifier through Argo CD’s proxy extension under:

- `baseUrl`: `/extensions/trustflow` (default in the UI extension)
- backend service URL: `http://trustflow-verifier.argocd.svc.cluster.local:8080`

Those are configured in `argocd/argocd-proxy-extension.yaml`.

Important: `argocd-cmd-params-cm` is read on `argocd-server` startup. If you apply
`argocd/argocd-proxy-extension.yaml` to an existing cluster, you must restart
`argocd-server` for `server.enable.proxy.extension: "true"` to take effect.
`hack/kind-up.sh` does this automatically.

## Troubleshooting

### UI shows: “Backend returned gzipped bytes…”

This means the UI extension received gzipped/binary bytes where it expected JSON.
Common causes:

- Argo CD proxy extension not actually enabled (missing `argocd-server` restart after updating cmd-params)
- Wrong `baseUrl` or backend wiring (proxy route hitting something other than the verifier)
- A proxy/load balancer stripping `Content-Encoding: gzip`

How to confirm what the browser is receiving:

1. In the TrustFlow panel, click the `provenance` link (it opens `/extensions/trustflow/verify?...`).
2. The response should be JSON. If it is not JSON, the issue is in the proxy path/config rather than verifier logic.

### Kyverno policy identity mismatches

If admissions fail due to identity constraints, update the placeholders described in:

- `policies/kyverno/README.md`

