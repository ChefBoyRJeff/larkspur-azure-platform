# Incident reports

[Back to the README](../../README.md)

Ten incidents. The first five are problems I ran into while building; I didn't plan them. The last five I caused on purpose (milestone M8, 11-17-2026 to 11-22-2026). Each report has the symptoms, the hypotheses I ruled in or out with evidence, the root cause, the fix, verification and prevention.

## Found while building

| Incident | What broke | Found during | Report |
|---|---|---|---|
| INC-001 | New SQL servers aren't allowed in East US on my subscription, and my first server name was reserved | Data tier build (M3) | [INC-001](INC-001-sql-region-restricted.md) |
| INC-002 | A delete lock on the SQL server and Key Vault blocked the private endpoint teardown | Data tier build (M3) | [INC-002](INC-002-lock-blocks-private-endpoint-teardown.md) |
| INC-003 | The first pipeline deploy lacked a linked-scope permission and hit a pending delete | Pipeline (M5) | [INC-003](INC-003-pipeline-deploy-linked-scope-and-pending-delete.md) |
| INC-004 | Teardown reported the managed group gone when it had only been refused the check | Pipeline (M5) | [INC-004](INC-004-teardown-false-positive-verification.md) |
| INC-005 | The 5xx metric alert didn't fire during a real outage | Monitoring (M6) | [INC-005](INC-005-5xx-metric-alert-did-not-fire.md) |

## Broken on purpose

I broke the platform five times on purpose and worked each one as on-call: symptoms first, then hypotheses ruled in
or out with evidence, the root cause, a fix through the normal path (pipeline or PR, not a portal patch), verification,
and an incident report with prevention. Each incident is a realistic mistake, the kind a well-meaning person makes.

| Incident | What broke | Layer | How I found it | Impact | Fix | Report |
|---|---|---|---|---|---|---|
| INC-006 | The SQL private DNS zone lost its VNet link (a "cleanup" delete) | Network / DNS | 5xx alert email; `/readyz` showed SQL resolving to a public IP | Lookups failed for 62 min 56 s | Pipeline redeploy recreated the link | [INC-006](INC-006-sql-private-dns-link-deleted.md) |
| INC-007 | The API identity lost its Key Vault Secrets User role | Authorization (403 naming the caller) | `/readyz` 503 | `/readyz` 503 for 9 min 38 s; lookups unaffected | Data-stack deploy behind its what-if gate | [INC-007](INC-007-api-identity-lost-key-vault-role.md) |
| INC-008 | A portal edit pointed `AZURE_CLIENT_ID` at the migrator identity | Authentication (no token issued) | 5xx alert email; revision diff | Lookups 500 for at most 23 min 37 s | Pipeline redeploy | [INC-008](INC-008-portal-edit-changed-api-client-id.md) |
| INC-009 | A PR renamed the `costCenter` tag key | Governance (Azure Policy Deny) | The PR's what-if: `RequestDisallowedByPolicy` | None: never deployed, but the PR was mergeable with a red check | `validate` runs on every PR and is required by a ruleset on `main` | [INC-009](INC-009-policy-denied-pr-tag-rename.md) |
| INC-010 | A keep-warm job called `/readyz` every 5 minutes | Cost / capacity | Database status and metrics; no alert fired | The free database never paused: about 2.3 days to the monthly limit, then locked until the next month | Deleted the job (mitigation); removed it, API `minReplicas: 1`, a required lint guard against `/readyz` in `infra/` | [INC-010](INC-010-keepwarm-job-blocked-sql-auto-pause.md) |

### What the five have in common

- The error type points at the layer. A DNS answer outside `10.60.1.x` is the network; a 403 that names the
  caller is authorization; `CredentialUnavailableError` with no token is authentication. INC-007 and INC-008 broke the
  same dependencies and were told apart in minutes by the error alone.
- Fixes go through the same path as every other change. Four of the five were fixed by a pipeline deploy or a PR,
  so the fix got the same what-if, approval and smoke tests. The one manual step (deleting the keep-warm job) was a
  mitigation, needed because the pipeline deploys in Incremental mode, which doesn't delete resources removed from
  the template.
- My guardrails had gaps, and the incidents found them. An alert that auto-resolves when traffic stops
  (INC-006), what-if noise that hides real drift (INC-008), a check that didn't block the merge (INC-009), and a design
  rule that lived only in a comment (INC-010). INC-006 even proposed a scheduled `/readyz` probe and warned it would
  keep the free database awake; INC-010 measured that warning.
- Least privilege held for everyone but me. `lark-dev` and `lark-ops` are Reader; every break needed my Owner
  account. In production, Owner would be a break-glass role.

### Measured along the way

| Measurement | Result |
|---|---|
| RBAC propagation (INC-007) | Removal effective within 1 min 44 s; the new grant within 26 s |
| 5xx alert latency | About 7–11 minutes after the first failures; it auto-resolves when traffic stops, even if the cause remains |
| Policy in the PR what-if (INC-009) | The read-only plan identity's what-if is denied by preflight; denials reach the activity log about 2 minutes later |
| Free SQL auto-pause (INC-010) | 15–17 minutes after the last use, even though the resource reports `autoPauseDelay: 60` |

What I'd do differently in production: an outside-in availability test that doesn't touch the database (or a
paid database tier where staying awake is fine); a scheduled drift check between deploys for values what-if can't
resolve; an alert on the free database's burn rate instead of only its 10,000 floor; and Owner as a break-glass role
with access reviews, not my daily account.
