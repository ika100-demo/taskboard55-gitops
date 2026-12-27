# taskboard55-gitops

GitOps repo for the taskboard55 system

GitOps repo for the **taskboard55** system (platform shape `system`). See `CLAUDE.md` for layout, pin policy and commands.

<!-- system:overview -->
## Components

| Component | Type | Repo | Environments |
|---|---|---|---|
| taskboard55-api | service | ika100-demo/taskboard55-api | dev, staging, prod |
| taskboard55-web | website | ika100-demo/taskboard55-web | dev, staging, prod |

## Environments

dev, staging, prod

## URLs

| Component | Environment | URL |
|---|---|---|
| taskboard55-api | dev | http://taskboard55-api.taskboard55-dev.localhost |
| taskboard55-api | staging | http://taskboard55-api.taskboard55-staging.localhost |
| taskboard55-api | prod | http://taskboard55-api.taskboard55-prod.localhost |
| taskboard55-web | dev | http://taskboard55-web.taskboard55-dev.localhost |
| taskboard55-web | staging | http://taskboard55-web.taskboard55-staging.localhost |
| taskboard55-web | prod | http://taskboard55-web.taskboard55-prod.localhost |

Hosts ending in `.localhost` answer on the local cluster's Gateway port.
<!-- /system:overview -->

```bash
devbox shell
devbox run cluster-up              # local k3d cluster + ArgoCD + credentials + root Application
# real cluster, by a human: KUBE_CONTEXT=<ctx> devbox run bootstrap
/component:add my-api my-web         # in Claude Code: declare components
devbox run quality                    # validate overlays + ApplicationSets
/instance:promote my-api --to staging   # pin staging to the dev image
```

Component PRs opened by `/component:ship` carry a `Service-ref: <owner>/<repo>@<branch>` line in their body; CI then validates the Components against that branch's CRDs. CI reads public component repos with its own token; private ones need the GitHub App (`cplat platform app setup`, then the variable `PLATFORM_APP_ID` and the secret `PLATFORM_APP_PRIVATE_KEY`) or, as the alternative, the secret `SERVICE_REPOS_READ_TOKEN` (Contents: read on the component repos): `gh secret set SERVICE_REPOS_READ_TOKEN -R <this repo>`; `cplat platform doctor` checks it. <!-- pragma: allowlist secret -->

Firing alerts become issues (spec 092): `.github/workflows/alerts.yml` polls every 15 minutes, only on the self-hosted runner (`CI_RUNNER`). Declare rules under `environments.<env>.observability` in `system.yaml` (`ServiceDown` is built in; `alerts: false` turns the poll off). Issues go to each component's `repo`, which needs the GitHub App (`cplat platform app setup`) or, as the alternative, the secret `ALERTS_TOKEN` (Issues: read and write; `cplat platform doctor` checks it), else to this repo. Try it: `gh workflow run alerts.yml -f dry_run=true`. See `CLAUDE.md`.

Updates to this skeleton: `/platform:update`.
