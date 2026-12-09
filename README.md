# Larkspur Logistics Azure Platform

The Azure platform behind a shipment-tracking API for Larkspur Logistics, a fictional regional freight carrier. I built it end to end in my own subscription: a container app in a VNet, a SQL database and Key Vault with public access turned off, managed identities instead of passwords, a GitHub Actions pipeline with no stored secrets, alerts, tested restores, and Azure Policy guardrails. Then I broke it on purpose five times and worked each break like an on-call engineer. It's a single-subscription portfolio project run with production habits, not a production system with real customers, and it had to fit a $5 a month budget.

> **Status:** done. I built it in ten milestones (M0 to M9) between 11-12-2026 and 11-22-2026. The data tier is still deployed in `rg-lark-data`. The app stack only exists while I'm running a session, and nothing is running now. The read-only check on 12-09-2026 showed the database paused on the free tier, 99,003 of December's 100,000 vCore-seconds left (newest data point 12-05), and $0.73 spent since the cost report ([check](docs/evidence/check-2026-12-09.txt)).

| Piece | Where | Lifetime |
|---|---|---|
| Azure Policy, RBAC for Entra groups, $5 budget | `rg-lark-data`, `rg-lark-app`, subscription | Permanent |
| SQL Database (free tier, Entra-only, public access off) and Key Vault (RBAC, public access off) | `rg-lark-data` | Permanent |
| Private DNS zones, managed identities, Log Analytics `log-lark`, action group, alerts, workbook | `rg-lark-data` | Permanent |
| VNet, NSGs, private endpoints, Container Apps environment, the API and its jobs, the 5xx alert | `rg-lark-app` (plus `rg-lark-app-infra`, which Azure manages) | One session: deployed by the pipeline, torn down after |
| Two pipeline identities (OIDC) and three custom roles | Microsoft Entra ID | Permanent |

## Architecture

```mermaid
flowchart LR
  user["Customer / smoke tests"] -->|HTTPS| lb["Public IP + load balancer<br/>rg-lark-app-infra (managed)"]
  subgraph gh["GitHub"]
    pr["Pull request: lint, what-if, guardrail<br/>(required on main)"]
    dep["deploy / teardown<br/>approval on production"]
    img["GHCR image<br/>tagged by commit SHA"]
  end
  subgraph app["rg-lark-app · East US · rebuilt every session"]
    subgraph vnet["vnet-lark 10.60.0.0/16"]
      subgraph aca["snet-aca · cae-lark (Container Apps)"]
        api["ca-lark-tracking-api<br/>1 replica, managed identity"]
        jobs["jobs: migrate, dnscheck, drill"]
      end
      subgraph pe["snet-pe · NSG: only snet-aca to 1433/443"]
        pesql["pe-lark-sql"]
        pekv["pe-lark-kv"]
      end
    end
    a5xx["alert-lark-api-5xx"]
  end
  subgraph data["rg-lark-data · persistent"]
    sql[("SQL Database, free tier<br/>Central US, public access off")]
    kv["Key Vault<br/>public access off"]
    dns["Private DNS zones"]
    ids["Managed identities"]
    law["log-lark (Log Analytics)"]
    ops["Action group, alerts, workbook"]
  end
  lb --> api
  api --> pesql --> sql
  api --> pekv --> kv
  jobs --> pesql
  api -. resolves .-> dns
  aca -. logs .-> law
  ids -. used by .-> api
  img --> api
  dep -->|"OIDC, gh-lark-deploy"| app
  pr -->|"OIDC, gh-lark-plan (read + what-if)"| app
```

There are two stacks because they live for different lengths of time. The data tier stays deployed and costs almost nothing when idle. The app stack (VNet, endpoints, Container Apps) bills by the hour, so the pipeline builds it for a session and tears it down afterward. The subnet and IP addresses are on the [network page](docs/design/network-and-data.md#addresses).

## Governance

Azure Policy is assigned at resource-group scope, not subscription scope, because my subscription also holds my other projects. Every Larkspur resource needs a `costCenter` tag and has to be in an allowed region, and SQL public network access is denied in `rg-lark-data`. I wrote custom non-compliance messages, so the deny error itself tells you the rule ("Every Larkspur resource needs a costCenter tag…"). People get access through Entra groups only: `lark-dev` is Reader, `lark-ops` is Reader plus Monitoring Contributor on the data tier, and only a separate `lark-sql-admins` group administers the database. The first what-if after deploying showed drift on every policy assignment. Azure now versions built-in policies and stores `1.*.*` when you don't set a version, so I pinned `definitionVersion: '1.*.*'`. That stopped the drift and also means a 2.x version can't silently change my guardrails. Details: [prerequisites and governance](docs/design/governance.md).

## Private network and data

The API runs in `snet-aca`. SQL and Key Vault are reachable only through private endpoints in `snet-pe`, and the NSG on that subnet allows only the app subnet on 1433 and 443, with an explicit deny for the rest of the VNet at 4000. I turned on NSG enforcement for private endpoints, because without it Azure ignores NSG rules for endpoint traffic and those rules would do nothing.

I tested the network block with a request that could actually reach the network rule. My first "public access is blocked" test used a SQL login, and SQL rejected the login type before it ever checked the network, so that test only proved Entra-only auth. The retest used a valid Entra token from a `lark-sql-admins` member and got error 47073, "Deny Public Network Access is set to Yes". Key Vault answers `ForbiddenByConnection` from the internet.

SQL is in Central US and everything else is in East US, because my subscription can't create new SQL servers in East US ([INC-001](docs/incidents/INC-001-sql-region-restricted.md)). The private endpoint connects across regions. The `CanNotDelete` lock sits on the database, not the server. A server lock also covered the private endpoint connection records and blocked my teardown ([INC-002](docs/incidents/INC-002-lock-blocks-private-endpoint-teardown.md)). Details: [network, data and secrets](docs/design/network-and-data.md).

## The tracking API on Container Apps

The API is a small FastAPI app:
- `/healthz` checks that the process is up.
- `/readyz` checks DNS, SQL and Key Vault through the managed identity.
- `/shipments/{trackingNumber}` returns a shipment, and rejects a badly formatted number before it ever touches the database.

There are no passwords anywhere. The app gets an Entra token from its user-assigned managed identity and hands it to the ODBC driver. Inside the database that identity is a user with SELECT on one table. A second identity, the migrator, runs the schema job and is an admin only through the `lark-sql-admins` group. If the API identity were compromised, it couldn't change data.

I created the database user from the identity's client ID (`WITH SID`), which avoids giving the SQL server directory read permissions. Migrations and recovery drills run as Container Apps jobs inside the VNet, because the database accepts nothing from outside. The image is a public GHCR package tagged by commit SHA, which costs $0 where Container Registry Basic would be about $0.17 a day. Health probes call `/healthz`, never `/readyz`: a probe that touched SQL every few seconds would keep the free database from ever pausing. Details: [Container Apps and the API](docs/design/container-apps-and-api.md).

## Deployment pipeline

GitHub Actions signs in to Azure with OIDC, so no client secret is stored anywhere. There are two identities:
- `gh-lark-plan` trusts pull requests only. It can read and run what-if, nothing else.
- `gh-lark-deploy` trusts only the `production` environment, which needs my approval and allows only `main`.

Every pull request runs lint, what-if and a guardrail. The guardrail tries a real deployment as `gh-lark-plan` and fails the PR unless Azure refuses it with `deployments/write`, because a role that's "supposed to be read-only" isn't a control until it's tested. A deploy runs these steps in order:
1. Checks that the image exists in GHCR before touching Azure.
2. Deploys the app stack.
3. Runs the migration job inside the VNet.
4. Smoke-tests the API from the internet.
5. Runs what-if again, and fails if it shows anything beyond documented noise.

It took three runs to get a clean deploy. Run 1 hit a missing permission on the linked scope and a pending delete ([INC-003](docs/incidents/INC-003-pipeline-deploy-linked-scope-and-pending-delete.md)). Run 2 deployed, but the idempotency check caught 4 real changes, which I fixed in the template. Run 3 passed every step. Teardown had a bug too: it reported the Container Apps managed group "gone" when it had only been refused permission to check, and now it fails instead ([INC-004](docs/incidents/INC-004-teardown-false-positive-verification.md)).

Since [INC-009](docs/incidents/INC-009-policy-denied-pr-tag-rename.md), a ruleset on `main` requires all three checks. Details: [deployment pipeline](docs/design/pipeline.md).

## Monitoring

Everything alerts to one action group:
- `alert-lark-sql-free-amount` warns before the free database runs out of vCore-seconds.
- `alert-lark-data-resource-health` covers Azure-side outages only.
- `alert-lark-api-5xx` is a log search alert on `ContainerAppHTTPLogs`, deployed with each session.

My first 5xx alert was a metric alert, and it didn't fire during a real outage. I flipped the SQL NSG rule to Deny and sent 10 requests that all returned 500, but the `Requests` metric recorded only 2 of at least 15 requests that session. The ingress log had every one, so I rebuilt the alert on the log ([INC-005](docs/incidents/INC-005-5xx-metric-alert-did-not-fire.md)). On the repeat test, the alert fired 9 minutes after the failing requests finished and resolved after the fix.

The Larkspur Operations workbook is deployed from code. My own tag policy blocked saving it in the portal, because the Save dialog has no tags field. Details: [monitoring and alerts](docs/design/observability.md).

## Recovery drills

I ran three drills on 11-17-2026:
- Corrupted data: I overwrote every shipment's status, then did a point-in-time restore to a copy taken 2 seconds before the bad update and copied the good values back. 0 rows were lost (RPO). The restore itself took 19 min 58 s, and the whole recovery took 61 min 22 s (RTO). About 20 minutes of that was Azure. The rest was me: log latency, waiting for a log backup, checking, and an unexpected PC reboot.
- Deleted secret: `/readyz` went to 503 while shipment lookups kept working. Recovering the secret from soft delete took 5.7 s, and it came back with the same version and fingerprint.
- Bad release: I merged a query that read a column that doesn't exist. The deploy's smoke test caught it, and I rolled back by redeploying the last good image through the pipeline. Customers could see the bad release for 4 min 43 s.

Details: [backup and recovery drills](docs/design/recovery-drills.md).

## Incidents

Ten incident reports. Five came up while I was building, and the five below I caused on purpose and worked from symptoms to root cause. The full index is in [docs/incidents](docs/incidents/README.md).

| Incident | What broke | How I told |
|---|---|---|
| [INC-006](docs/incidents/INC-006-sql-private-dns-link-deleted.md) | The SQL DNS zone lost its VNet link | `/readyz` showed SQL resolving to a public IP. Down 62 min 56 s |
| [INC-007](docs/incidents/INC-007-api-identity-lost-key-vault-role.md) | The API identity lost its Key Vault role | A 403 that named the caller: authorization |
| [INC-008](docs/incidents/INC-008-portal-edit-changed-api-client-id.md) | A portal edit gave the app the wrong client ID | `CredentialUnavailableError` and no 403: authentication |
| [INC-009](docs/incidents/INC-009-policy-denied-pr-tag-rename.md) | A PR renamed the `costCenter` tag | Policy denied the PR's what-if, but the PR could still be merged |
| [INC-010](docs/incidents/INC-010-keepwarm-job-blocked-sql-auto-pause.md) | A keep-warm job called `/readyz` every 5 minutes | No alert fired; database metrics showed it never paused |

INC-007 and INC-008 broke the same dependencies, and the error alone told them apart in minutes. Four of the five were fixed through the pipeline or a PR, not a portal patch. In all five, my own guardrails had a gap and the incident found it. INC-010 is the one I like to tell: a design rule that only lived in a code comment is now a required lint check. My [larkspur-ops-automation](https://github.com/ChefBoyRJeff/larkspur-ops-automation) repo now watches this platform on a schedule for the kinds of drift these incidents showed.

## Cost

The whole build cost $1.68 in actual charges from 11-01-2026 to 11-22-2026, and about a third of that was the paid database copy the restore drill needed ([cost report](docs/cost-report.md)). With no session running, it costs about $1.26 a month for the two private DNS zones. SQL, Key Vault and Log Analytics round to $0. A session hour is about $0.06 for the private endpoints and the environment's load balancer. Before building anything I checked prices with the Retail Prices API and put a $5 budget on the resource groups. I also named the Container Apps managed resource group, so the budget could see its load balancer.

## Security

No passwords or client secrets anywhere: the app uses managed identities and the pipeline uses OIDC. The four values stored as GitHub secrets (tenant, subscription and two client IDs) are identifiers, kept out of logs. SQL and Key Vault have public access off, and policy blocks turning SQL public access back on. The plan identity is proven read-only on every PR. Values that identify my tenant (group object IDs, my alert email) live in gitignored `*.local.bicepparam` files, and evidence files are sanitized.

## Repository layout

| Path | Contents |
|---|---|
| `app/` | FastAPI API, migration (`python -m larkspur.migrate`) and recovery drills (`python -m larkspur.drill`), unit tests, Dockerfile |
| `infra/governance/` | Resource groups, policy assignments, group RBAC (subscription scope) |
| `infra/data/` | The persistent tier: SQL, Key Vault, DNS zones, identities, Log Analytics, alerts, workbook |
| `infra/app/` | The session stack: VNet, NSGs, DNS links, private endpoints, Container Apps, 5xx alert |
| `infra/budget.bicep`, `infra/shared/` | $5 budget; shared naming |
| `identity/` | Custom role definitions for the pipeline identities |
| `.github/workflows/` | `app-image`, `validate` (every PR), `deploy` and `teardown` (approval required) |
| `scripts/` | Teardown, one-time pipeline setup, the idempotency filter, drill and DNS-check helpers |
| `docs/` | [Design pages](docs/design/), [session runbook](docs/runbooks/sessions.md), [incident reports](docs/incidents/README.md), [cost report](docs/cost-report.md), [interview guide](docs/interview-guide.md), the original [plan](docs/plan.md), and [evidence](docs/evidence/) for every milestone |

## Limitations

- I approve my own deploys, and Owner is my everyday account. In production I'd want a second approver and Owner as a break-glass role.
- There's one environment. Production would add a non-production environment that deploys on merge.
- What-if can't resolve some values, so INC-008's portal edit looked like noise to the idempotency check. The ops project's scheduled drift check covers that case now, but the deploy-time filter still matches strings.
- There's no outside-in availability test, because a scheduled `/readyz` call would keep the free database awake (INC-010).
- The app runs in single revision mode, so a new release serves customers right away. Multiple revision mode would let me smoke-test at 0% traffic first.
- Backups are locally redundant, with no zone redundancy and no WAF, to stay on the free tier and the budget.

Larkspur Logistics is fictional, and all shipment data is synthetic. Everything ran in my own Azure subscription.
