# enterprise-platform-tenant-provisioning

Tenant Provisioning Service (TPS) application repository for the Enterprise
Platform.

This repository owns the TPS Helm chart, per-environment values, and its ArgoCD
GitOps manifests. The platform repository only registers it.

## Layout

```text
chart/                  Helm chart
environments/dev/       dev values (namespace apps-tenant-provisioning-dev)
environments/qa/        qa values (namespace apps-tenant-provisioning-qa)
environments/prod/      production values (namespace apps-tenant-provisioning-prod)
gitops/                 ArgoCD ApplicationSet
```

The chart creates the namespace and baseline ResourceQuota/LimitRange when
`namespace.create` and `quota.enabled` are true. Production secrets are expected
to be SealedSecrets (`secrets.sealed: true`); replace the
`REPLACE_WITH_KUBESEAL_*` placeholders for the target cluster.

The ArgoCD API token used by TPS to trigger tenant syncs is a platform
integration credential. In sealed mode the plaintext repository credential is
not rendered by this chart; provision it through the platform onboarding flow.

Each environment uses a `fullnameOverride` so cluster-scoped RBAC and
`gitops`-namespace objects do not collide across `dev`, `qa` and `prod`. The
shared `tenants-repo-credentials` Secret is rendered only by `dev` through
`argocdRepositorySecret.enabled`; `qa` and `prod` reuse the same repository
credential.

## Validation

```bash
helm lint chart
for env in dev qa prod; do
  helm template tenant-provisioning chart \
    -n "apps-tenant-provisioning-${env}" \
    -f "environments/${env}/values.yaml"
done
```

## Onboarding

```bash
bash automation/app/run-app.sh onboard --app tenant-provisioning \
  --repo https://github.com/JFranOFigueroa/enterprise-platform-tenant-provisioning.git \
  --apply
bash automation/app/run-app.sh deploy --app tenant-provisioning
bash automation/app/run-app.sh verify --app tenant-provisioning
```
