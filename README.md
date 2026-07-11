# e2e-dependency

Minimal application used as a **dependency** in the Okteto CLI end-to-end tests
(`integration/okteto` → `TestDependencies`).

It exists to exercise the dependencies feature reliably, without the heavier
`okteto/movies` app (postgres/bitnami image + image builds) that flakes on the
CI cluster.

## What it does

`okteto deploy` runs the manifest in `okteto.yml`, which applies `k8s.yml`:
a single `nginx:alpine` Deployment plus a Service with
`dev.okteto.com/auto-ingress: "true"`, so Okteto exposes an endpoint at
`https://e2e-dependency-<namespace>.<subdomain>` that returns a non-empty page.

The parent manifest declares `variables` under the dependency; Okteto
propagates them as `OKTETO_DEPENDENCY_<NAME>_VARIABLE_<VAR>` to the parent, so
this repo does not need to export anything for that.

## Contract expected by the test

- Deploys a reachable endpoint named `e2e-dependency`.
- Deploys fast and reliably (public `nginx:alpine`, no builds, no databases).
