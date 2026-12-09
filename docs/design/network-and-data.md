# Network, data and secrets

[Back to the README](../../README.md)

Built on 11-12-2026 as milestones M2 and M3. Evidence: the `m2-*` and `m3-*` files in [evidence](../evidence/).

## Addresses

```
  Internet ──HTTPS──▶ public IP (rg-lark-app-infra, managed by Container Apps)
                           │
                          vnet-lark 10.60.0.0/16  (East US, rg-lark-app: rebuilt every session)
                          ├─ snet-aca 10.60.0.0/27   cae-lark (Container Apps, Consumption, external)
                          │                          ├─ ca-lark-tracking-api  API, identity id-lark-tracking-api, 1 replica always on
                          │                          ├─ job-lark-migrate      schema/seed/app user/secret, identity id-lark-migrator
                          │                          ├─ job-lark-dnscheck     resolves the data tier from inside the VNet
                          │                          └─ job-lark-drill        M7 recovery drills, identity id-lark-migrator
                          └─ snet-pe  10.60.1.0/27   NSG: only snet-aca -> 1433 / 443
                               ├─ pe-lark-sql 10.60.1.5 ──▶ sql-lark-… (Central US) ─ sqldb-lark-tracking (free tier, locked)
                               └─ pe-lark-kv  10.60.1.4 ──▶ kv-lark-… (East US, purge protection)

  rg-lark-data (persistent): SQL server + database, Key Vault, private DNS zones, log-lark (Log Analytics),
                             managed identities id-lark-tracking-api and id-lark-migrator,
                             ag-lark-ops (email), SQL free-amount and Resource Health alerts,
                             Larkspur Operations workbook
  rg-lark-app alerting:      alert-lark-api-5xx, a log search alert on ContainerAppHTTPLogs (rebuilt every session)
  Image: ghcr.io/chefboyrjeff/larkspur-tracking-api (public GHCR package, built by GitHub Actions)
  Pipeline: GitHub Actions with OIDC (no secrets). Pull requests: validate as gh-lark-plan (read + what-if only).
            deploy / teardown: manual, behind my approval on the "production" environment, as gh-lark-deploy.
            main: a ruleset requires a pull request and all three validate checks (INC-009).
    privatelink.database.windows.net   A sql-lark-… -> 10.60.1.5   (written by the endpoint's DNS zone group)
    privatelink.vaultcore.azure.net    A kv-lark-…  -> 10.60.1.4

  From the internet: SQL refuses connections (error 47073), Key Vault returns ForbiddenByConnection.
```

## Network

### What I built

- `infra/data/` -> `rg-lark-data`: private DNS zones `privatelink.database.windows.net` and
  `privatelink.vaultcore.azure.net` (persistent, shared platform service).
- `infra/app/` -> `rg-lark-app`: `vnet-lark` (10.60.0.0/16) with `snet-aca` (10.60.0.0/27, delegated to
  `Microsoft.App/environments`) and `snet-pe` (10.60.1.0/27), an NSG on each, and VNet links into both zones.
- `scripts/Remove-LarkAppResources.ps1`: my end-of-session teardown.

| NSG | Priority | Rule | Purpose |
|---|---|---|---|
| nsg-lark-aca | 100 | AzureLoadBalancer -> 30000-32767 | Health probes to the environment nodes |
| | 110 | snet-aca ↔ snet-aca | Container Apps infrastructure traffic |
| | 120 | Internet -> 80, 443, 31080, 31443 | Public tracking API and environment edge proxy |
| | 4000 | Deny VirtualNetwork | Overrides the default `AllowVnetInBound` |
| nsg-lark-pe | 100 | snet-aca -> 1433 | App to SQL private endpoint |
| | 110 | snet-aca -> 443 | App to Key Vault private endpoint |
| | 4000 | Deny VirtualNetwork | Only the app subnet reaches the private endpoints |

### Key decisions

- Two stacks split by lifecycle. The DNS zones are persistent and shared; the VNet and everything in it are
  rebuilt each session. The VNet links are children of the zones, so they deploy into `rg-lark-data` from the app
  stack.
- I explicitly enabled NSG enforcement for private endpoints (`privateEndpointNetworkPolicies:
  NetworkSecurityGroupEnabled`). Without it, Azure ignores NSG rules for traffic to private endpoints, and the
  `nsg-lark-pe` rules would be decoration.
- Explicit `Deny-VNet-Inbound` at 4000 on both NSGs. Azure's default `AllowVnetInBound` would let anything in
  the VNet, and later anything peered or connected over VPN (depots), reach the data path.
- Private subnets (`defaultOutboundAccess: false`): no implicit internet egress. In M4 I have to verify the
  Container Apps environment's own outbound path still pulls images and reaches Entra ID.
- My teardown empties `rg-lark-app` but keeps the group, because the group carries the M1 policy and RBAC
  assignments. The script deletes in dependency order (DNS links -> app -> environment -> private endpoints -> VNet ->
  NSGs -> identities), leaves unknown resource types alone and reports them, and verifies the group is empty.

### Verification

| Check | Result |
|---|---|
| Lint, both stacks | exit 0 |
| Deploy, both stacks | `Succeeded`; no policy denials |
| `global` resources vs the allowed-locations policy | DNS zones and links allowed (the built-in exempts `global`) |
| Zones and links | 1 link per zone, `Completed`, auto-registration off, `costCenter` tag present |
| Subnets | delegation, NSGs, `NetworkSecurityGroupEnabled` on `snet-pe`, default outbound off |
| Rebuild from code + what-if | `5 no change` (after the fix below) |
| Teardown | links -> VNet -> NSGs deleted, `rg-lark-app` empty, zones kept, guardrails still assigned |

### Problems I found and fixed

1. What-if drift on `vnet-lark`. The post-deploy what-if reported `- properties.privateEndpointVNetPolicies:
   "Disabled"`. Azure stores this VNet-level property (API 2024-03-01 and later) with a default, and my template
   didn't declare it. I declared `privateEndpointVNetPolicies: 'Disabled'`.
2. My first fix didn't reach the deployment. The re-run still showed the drift. When I checked the file that was
   actually used, it was the old version (no `privateEndpointVNetPolicies` line, 6,291 bytes instead of 6,655), so
   the deployment had run against stale code. With the corrected file in place (verified by content and size), a
   full rebuild from code returned `5 no change`. My takeaway: when a fix "doesn't work", verify the artifact that
   was deployed before changing the fix.

## Data and secrets

### What I built

- `infra/data/modules/sql.bicep`: SQL logical server `sql-lark-…` in Central US with Microsoft Entra-only
  authentication (admin = the `lark-sql-admins` group), public network access disabled, TLS 1.2; and the
  `sqldb-lark-tracking` database on the free tier (`useFreeLimit`, `AutoPause` at the monthly limit), protected
  by a `CanNotDelete` lock.
- `infra/data/modules/keyvault.bicep`: Key Vault `kv-lark-…` in East US with Azure RBAC authorization, public
  network access disabled, network ACL `Deny` with no trusted-service bypass, soft delete (7 days) and purge
  protection.
- `infra/app/modules/private-endpoints.bicep`: `pe-lark-sql` and `pe-lark-kv` in `snet-pe`, each with a DNS zone
  group that writes its private A record into the shared zone and removes it when the endpoint is deleted.
- `infra/shared/naming.bicep`: deterministic, globally unique names that both stacks import, so the stack that
  creates the SQL server and the stack that points an endpoint at it can never disagree.

### Key decisions

- No passwords anywhere. Entra-only authentication means no SQL logins exist; in M4 the app will connect with
  its managed identity.
- Private-only data tier. Public network access is off on both services, and the M1 policy denies anyone who
  tries to turn SQL public access back on.
- Protection where the data is ([INC-002](../incidents/INC-002-lock-blocks-private-endpoint-teardown.md)). I
  first locked the SQL server and Key Vault, but a lock also covers the private endpoint connection records Azure
  deletes with each endpoint, so it blocked my teardown. I moved the lock to the database and rely on soft delete +
  purge protection for Key Vault.
- SQL in Central US, everything else in East US ([INC-001](../incidents/INC-001-sql-region-restricted.md)). My
  subscription is restricted from creating new SQL servers in East US and four other US regions. The private
  endpoint stays in vnet-lark and connects across regions, and only `rg-lark-data` allows `centralus`.

### Verification

| Check | Result |
|---|---|
| SQL server | `centralus`, public access `Disabled`, Entra-only, admin `lark-sql-admins` (Group), TLS 1.2 |
| Database | `GP_S_Gen5`, `useFreeLimit: true`, `AutoPause`, online |
| Key Vault | RBAC, public access `Disabled`, ACL `Deny`/`None`, purge protection, 7-day soft delete |
| Private endpoints | both `Approved`; SQL endpoint in East US -> server in Central US |
| Private DNS | `sql-lark-…` -> 10.60.1.5, `kv-lark-…` -> 10.60.1.4 (match the endpoint NICs) |
| SQL login from the internet with a SQL login | refused: "Azure Active Directory only authentication is enabled" |
| SQL from the internet with a valid Entra admin token | refused: "Deny Public Network Access is set to Yes", error 47073 |
| Key Vault data plane from the internet | `ForbiddenByConnection` |
| Re-enable SQL public access | `RequestDisallowedByPolicy` with my custom message; still `Disabled` |
| Delete the database | `ScopeLocked`; database still present |
| Rebuild from code + what-if | data `6 no change`; app shows only the known DNS zone group noise (below) |
| Teardown with the database lock in place | both endpoints, VNet and NSGs deleted; 0 A records left; data tier intact |

### Problems I found and fixed

1. SQL region restriction and a reserved name: see [INC-001](../incidents/INC-001-sql-region-restricted.md).
2. Lock blocked endpoint teardown: see [INC-002](../incidents/INC-002-lock-blocks-private-endpoint-teardown.md).
3. A test that didn't test what I meant. My first "public access is blocked" check used a SQL login, and the
   gateway rejected the login type before it ever evaluated the network rule. That proved Entra-only auth, not the
   network block. I reran the check with a valid Entra token from a `lark-sql-admins` member, which reaches the
   network rule, and got error 47073. A test only proves what it actually exercises.
4. What-if drift. The database's `createMode` is write-only (Azure never returns it), so I removed it from the
   template, since `Default` is what Azure uses anyway. The private endpoints' `isIPv6EnabledPrivateEndpoint` is
   returned by Azure but missing from Bicep's type definitions, so I declare it and suppress the type warning with a
   comment explaining why.

Known what-if noise (accepted): each private endpoint's DNS zone group shows
`- etag / id / properties.provisioningState / type` under `privateDnsZoneConfigs`. These are read-only properties
Azure adds to every zone config, and a template can't declare them. They don't indicate drift.
