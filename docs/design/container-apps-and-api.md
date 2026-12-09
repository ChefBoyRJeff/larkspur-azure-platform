# Container Apps and the tracking API

[Back to the README](../../README.md)

Built on 11-12-2026 and 11-13-2026 as milestones M4a and M4b. Evidence: the `m4a-*` and `m4b-*` files in [evidence](../evidence/).

## Container Apps environment

### What I built (`infra/app/modules/container-apps.bicep`, `infra/data/modules/log-analytics.bicep`)

- `cae-lark`: a workload-profiles Container Apps environment (Consumption profile only) injected into `snet-aca`,
  external, sending logs to `log-lark`.
- `ca-lark-hello`: Microsoft's public quickstart image with external ingress, scaling 0–1. It's a stand-in that
  proves ingress and egress before my own code runs on the platform.
- `job-lark-dnscheck`: a one-shot job that resolves the SQL and Key Vault names from inside the VNet and prints the
  answers.
- `log-lark`: a Log Analytics workspace in `rg-lark-data` with a 0.1 GB/day cap and 30-day retention, so session
  logs survive teardown.

### Key decisions

- Consumption only, no environment private endpoint. Apps scale to zero and stay inside the monthly free grant,
  and there's no dedicated-plan "management hour" charge (M0 pricing). (Since INC-010 the API keeps one replica
  running during a session; the jobs still scale to zero.)
- I named the managed resource group. A VNet-integrated environment creates its own group with a Standard Load
  Balancer and public IPs, billed separately from Container Apps. Under the default `ME_…` name my budget (which
  filters by resource group) wouldn't have seen that cost, so I set `infrastructureResourceGroup` to
  `rg-lark-app-infra` and added it to the budget.
- Egress from a private subnet. In M2 I made the subnets private (`defaultOutboundAccess: false`) and flagged a
  risk that the environment couldn't pull images. The environment's own load balancer provides the outbound path,
  and the image pull succeeded.
- A job to prove DNS. My PC resolves the SQL name to a public IP, so only something inside `vnet-lark` can show
  the private zone's answer. A job is the right shape for that: it runs once and exits. The database migration in M4b
  uses the same pattern.
- Log Analytics moved forward from M6, because the environment needs a log destination and the DNS check reads
  its output from the logs.

### Verification

| Check | Result |
|---|---|
| Environment | `Succeeded`, external, Consumption, logs to `log-lark`, managed group `rg-lark-app-infra` |
| Managed group | load balancer + public IP, both carrying my `costCenter` tag (copied from the environment) |
| Budget | covers `rg-lark-data`, `rg-lark-app`, `rg-lark-app-infra` |
| Ingress and egress | HTTP 200 from my PC; the image was pulled through the private subnet |
| DNS from inside the VNet | `sql-lark-….database.windows.net -> 10.60.1.5`, `kv-lark-….vault.azure.net -> 10.60.1.4` (match the endpoint NICs) |
| Teardown | apps, job, environment, endpoints, VNet and NSGs deleted; `rg-lark-app-infra` removed by Azure; data tier intact |

Log Analytics stores times in UTC; the DNS check ran at 02:45 UTC, which is 11-12-2026 09:45 PM EST.

Operational note: deleting the environment is slow. My teardown took 29 minutes (09:57 PM–10:26 PM EST), most of it
waiting for the environment and its managed group to go away. The environment's load balancer and IPs bill until
then, so I start teardown as soon as I'm done with a session.

### What-if after deploy

| Item | Classification |
|---|---|
| Environment `appLogsConfiguration.customerId` shown as `[reference(...)]` | What-if limitation: it can't evaluate a reference into another resource group (same class as the `@secure()` noise in M0). Accepted. |
| Environment `peerAuthentication` / `peerTrafficConfiguration` (`false`) | Defaults the template doesn't declare yet. I'm declaring them in M4b. |
| `ca-lark-hello` `traffic`, `maxInactiveRevisions`, `exposedPort`, `runningStatus` | Defaults plus a read-only status on the stand-in app. The M4b app module declares the settable ones. |
| DNS zone groups | Known read-only noise (see M3) |

## Shipment-tracking API

### What I built

- `app/`: a small FastAPI service. `GET /healthz` checks the process is alive, `GET /readyz` checks private DNS, SQL
  and Key Vault through the managed identity, and `GET /shipments/{trackingNumber}` returns a shipment. Tracking
  numbers are validated (`LRK` + 6 digits) before any database call.
- `app/larkspur/migrate.py`: an idempotent migration that runs as a Container Apps job. It creates `dbo.Shipments`,
  seeds 5 synthetic shipments, creates the app's database user with `SELECT` on that one table, and generates the
  carrier API key in Key Vault without ever printing it.
- `.github/workflows/app-image.yml`: runs the unit tests, builds the image and publishes it to GitHub Container
  Registry. It needs no Azure credentials.
- `infra/data/modules/identities.bicep`: persistent user-assigned identities `id-lark-tracking-api` (Key Vault
  Secrets User) and `id-lark-migrator` (Key Vault Secrets Officer, and a member of `lark-sql-admins`).
- `infra/app/modules/container-apps.bicep`: `ca-lark-tracking-api` and `job-lark-migrate`, both running my image.

### Key decisions

- No passwords anywhere. The app gets an Entra token from its managed identity and passes it to the ODBC
  driver. There's no connection-string secret to store, rotate or leak.
- Two identities, two blast radiuses. The API can only read shipments and read secrets. Database administration
  belongs to the migrator, which is an admin only through the `lark-sql-admins` group. If the API were compromised,
  it couldn't change or drop data.
- The app's database user is created by SID (`CREATE USER … WITH SID = <client ID>, TYPE = E`). The usual
  `FROM EXTERNAL PROVIDER` form makes SQL look the identity up in Microsoft Graph, which would mean granting the SQL
  server directory-read permissions. Creating the user from the client ID avoids that.
- Persistent identities in `rg-lark-data`. The app stack is rebuilt every session; an identity rebuilt with it
  would get a new client ID each time, leaving stale database users and role assignments. The migration also
  detects a client-ID mismatch and recreates the user if an identity is ever replaced.
- Migrations run as a job inside the VNet. The database accepts no public connections, so schema changes run
  from inside `vnet-lark`, the same pattern I proved with the DNS check in M4a.
- Probes hit `/healthz`, never `/readyz`. A probe that touched the database every few seconds would stop the
  free-tier database from auto-pausing and would fail every time it resumed.
- Public GHCR image instead of Azure Container Registry. The image holds no secrets, and a public GHCR package
  costs nothing, versus about $0.17/day for Container Registry Basic.

### Verification (11-13-2026)

| Check | Result |
|---|---|
| Unit tests in GitHub Actions | 5 passed; image published as `:main` and `:<commit SHA>` |
| Anonymous pull from GHCR | HTTP 200 (package is public) |
| Identities and roles | both identities in `rg-lark-data`; each holds only its own Key Vault role |
| `lark-sql-admins` | me + `id-lark-migrator` |
| Migration job (08:51 AM EST) | schema ok, 5 shipments seeded, `id-lark-tracking-api: SELECT on Shipments`, secret created, completed |
| `GET /healthz` | 200 |
| `GET /readyz` | 200: SQL resolves to 10.60.1.5 (private endpoint), 5 shipments, secret present (value never returned) |
| `GET /shipments/LRK100001` | 200 with the shipment, read by the managed identity over the private path |
| `GET /shipments/LRK999999` | 404 |
| `GET /shipments/not-a-number` | 400, rejected before any database call |
| What-if after deploy | no real drift (below); the M4a environment drift is gone |

### What-if after deploy

| Item | Classification |
|---|---|
| `AZURE_CLIENT_ID` / `APP_IDENTITY_CLIENT_ID` on the app and job, environment `customerId` | What-if can't resolve references into another resource group and shows the expression. The deployed values are correct: both identities authenticated. Accepted. |
| App `exposedPort: 0`, `runningStatus` | `exposedPort` applies only to TCP ingress; `runningStatus` is read-only. Accepted. |
| DNS zone groups | Known read-only noise (M3) |

Confirmed later: the [cost report](../cost-report.md) shows no Container Apps line at all for the whole project, so no management-hour charge.