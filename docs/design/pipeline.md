# Deployment pipeline

[Back to the README](../../README.md)

Built on 11-13-2026 as milestone M5. Evidence: the `m5-*` files in [evidence](../evidence/).

## What I built

- `.github/workflows/validate.yml`: runs on every pull request that touches infrastructure. It lints every Bicep
  entry point against the rules I set to `error` in `bicepconfig.json`, type-checks every parameter file, runs
  what-if against `rg-lark-app` and posts it to the run summary, and runs a guardrail: a real deployment attempt
  as the plan identity that must be refused.
- `.github/workflows/deploy.yml`: starts a session. It resolves the image tag, checks the image exists in GHCR,
  deploys, runs the migration job, smoke-tests the API from the internet, then runs what-if again and fails on any
  real drift.
- `.github/workflows/teardown.yml`: ends a session with my teardown script, then re-checks independently that
  `rg-lark-app` is empty and `rg-lark-app-infra` is gone.
- `scripts/Initialize-LarkPipeline.ps1`: the one-time admin setup. It creates three custom roles, two app
  registrations with GitHub OIDC federated credentials, and the role assignments. It's idempotent, syncs the roles
  from their JSON files, and writes a log with names, roles and scopes only.
- `scripts/whatif-drift.jq`: the idempotency filter. Each rule removes one documented kind of what-if noise;
  anything left is drift and fails the deploy.

## Identities

Neither identity has a client secret or certificate; both show `secrets=0 certificates=0`.

| Identity | Trusted only for | Roles |
|---|---|---|
| `gh-lark-plan` | `pull_request` | Larkspur What-If Reader on `rg-lark-app` and `rg-lark-data`: `*/read`, what-if and validate. No `deployments/write`. |
| `gh-lark-deploy` | `environment:production` (my approval required, `main` only) | Contributor on `rg-lark-app`; Larkspur Data-Tier Integrator on `rg-lark-data`; Larkspur Group Reader on the subscription |

Larkspur Data-Tier Integrator covers exactly what the app stack touches in the data tier: the VNet links, private
DNS records, auto-approval of the SQL and Key Vault private endpoint connections, attaching the two managed
identities, and pointing a diagnostic setting at `log-lark`. It can't change or delete the database, the vault, its
secrets, the identities or the zones. Larkspur Group Reader has one action, `resourceGroups/read`, so teardown can
prove the Container Apps managed group is gone (INC-004).

## Key decisions

- OIDC instead of a client secret. GitHub issues a short-lived token for each job and Microsoft Entra ID trusts it
  by its subject. There's no secret to store, rotate or leak. The four values I keep as GitHub secrets (tenant,
  subscription and two client IDs) are identifiers, not passwords; I store them as secrets to keep them out of logs.
- Trust is scoped by subject. My repository was created after GitHub switched to immutable OIDC subjects, so the
  subject includes the owner and repository IDs (`repo:ChefBoyRJeff@<ownerId>/larkspur-azure-platform@<repoId>:...`).
  A renamed or recreated repository with the same name can't reuse the trust. `gh-lark-plan` trusts pull requests
  only; `gh-lark-deploy` trusts the `production` environment only, which needs my approval and allows only `main`.
- Two identities, and I prove the read-only one is read-only. A role that's "supposed to" be read-only isn't a
  control until it's tested. The guardrail job tries a real deployment as `gh-lark-plan` on every pull request and
  fails the PR if it isn't refused with `deployments/write`.
- Deploys are started manually, not on every push. The app stack is torn down after every session for cost, so a
  push to `main` has nothing running to update. A session starts with `deploy` and ends with `teardown`, both behind
  my approval.
- The pipeline deploys only the app stack. Governance and the data tier hold policies, locks, role assignments and
  data. They stay deployed by me, and the deploy identity gets only what the app stack needs in `rg-lark-data`.
- The image is pinned to a commit SHA and checked before Azure is touched. By default the workflow deploys the
  last commit that changed `app/`, because infrastructure-only commits don't produce a new image. It confirms that
  tag exists in GHCR first, so a typo can't half-deploy the stack.
- Logs through an Azure Monitor diagnostic setting. The M4a setup put the workspace key in the template through
  `listKeys()`, so the key went through the deployment and even what-if had to read it. With a diagnostic setting the
  key never appears in the template or the deployment history. The deploy identity still needs
  `workspaces/sharedKeys/action` on `log-lark`, because Azure checks the destination too (INC-003).
- Idempotency is a gate, not a report. After every deploy, what-if must show no real change. The filter's rules are
  documented below; when the check found real drift on the new diagnostic setting, I fixed the template instead of
  adding a rule.
- One targeted retry. `deploy` retries once, only for Azure's "pending delete operation" conflict (INC-003). Every
  other failure stops the run with the full error message.

## What-if noise the idempotency filter removes

I investigated each of these before adding its rule.

| Rule | Why it's noise |
|---|---|
| DNS zone groups: `etag`, `id`, `provisioningState`, `type` inside `privateDnsZoneConfigs` | Read-only properties Azure returns (M3) |
| `properties.runningStatus` on the app | Read-only status (M4b) |
| `properties.configuration.ingress.exposedPort` | TCP-only setting Azure stores as 0 for HTTP apps (M4b) |
| Values shown as `[reference(...)]` | What-if can't resolve references into another resource group; the smoke tests prove the deployed values (M4a/M4b) |

## Verification (11-13-2026)

| Check | Result |
|---|---|
| Pipeline identities | 3 custom roles, 2 app registrations with 1 federated credential each, 0 secrets and 0 certificates, every assignment scoped as designed ([`m5-01`](../evidence/m5-01-pipeline-identity.txt), [`m5-08`](../evidence/m5-08-group-reader.txt)) |
| PR #1 `validate` | lint and build; what-if as `gh-lark-plan`: 14 to create, 9 to ignore; guardrail refused with `deployments/write` ([`m5-02`](../evidence/m5-02-validate-pr1.txt)) |
| Deploy run 1 | Failed: linked-scope permission and a pending delete (INC-003) ([`m5-03`](../evidence/m5-03-deploy-run1-failed.txt)) |
| Deploy run 2 | deploy, migration and smoke tests; failed: idempotency: 4 real changes on the new diagnostic setting ([`m5-05`](../evidence/m5-05-deploy-run2-drift.txt)) |
| Deploy run 3 | every step, Idempotency: PASS ([`m5-06`](../evidence/m5-06-deploy-run3-pass.txt)) |
| Smoke tests (run 3) | `/healthz` 200; `/readyz` 200 with SQL at 10.60.1.4 (private endpoint), 5 shipments, secret present; LRK100001 200; LRK999999 404; bad input 400 |
| Teardown run 1 | everything deleted; failed: the managed-group check was refused but reported "gone" (INC-004) ([`m5-07`](../evidence/m5-07-teardown-run1-forbidden.txt)) |
| Teardown run 2 | `rg-lark-app` empty, `rg-lark-app-infra` gone, proven by a real answer ([`m5-09`](../evidence/m5-09-teardown-run2-verified.txt)) |
| Log routing | rows in the resource-specific `ContainerAppConsoleLogs` table, after Azure's documented activation time of up to 90 minutes for a new diagnostic setting ([`m5-10`](../evidence/m5-10-log-routing.txt)) |

What I'd do differently in production: branch protection on `main` (done in M8: since INC-009 a ruleset requires a
pull request and all three `validate` checks), a second approver instead of approving my own deploys, and a separate non-production
environment that deploys automatically on merge.
