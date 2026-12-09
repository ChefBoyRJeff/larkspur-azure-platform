# Interview guide

How I talk about this project in an interview. I built it in my own Azure subscription for a fictional company while studying for AZ-104, so I call it a portfolio project, not production experience. Every number here comes from something I ran. The proof is in the [incident reports](incidents/README.md), the [design pages](design/) and [`evidence/`](evidence/).

## The 30-second version
I built the Azure platform for a shipment-tracking API: a container app in a VNet, SQL and Key Vault reachable only through private endpoints, managed identities instead of passwords, and a GitHub Actions pipeline that signs in with OIDC, so there are no stored secrets. Every change gets a what-if on its pull request and again after it deploys. Then I broke it five ways on purpose (a deleted DNS link, a removed role, a wrong client ID, a policy-breaking PR, a job that kept the free database awake) and worked each one from symptoms to root cause. I also restored the database to 2 seconds before a bad update with zero rows lost. The whole build cost $1.68.

## 3-5 minute walkthrough
Problem (30 s). Larkspur is a fictional freight carrier, and customers look up shipments through an API. I wanted the data side private and passwordless, deployed only through a pipeline, monitored, recoverable, and cheap enough to run on a $5 budget.

Architecture (60 s). The API runs in Azure Container Apps, injected into a VNet. SQL Database and Key Vault have public access turned off and are reachable only through private endpoints, with private DNS so the app resolves their private IPs. An NSG on the endpoint subnet allows only the app subnet. The app signs in with a user-assigned managed identity, and in the database that identity can only SELECT from one table. Azure Policy at resource-group scope enforces tags, regions and no public SQL. There are two stacks: the data tier stays deployed and costs almost nothing, and the app stack is built for a session and torn down after.

Delivery (45 s). GitHub Actions uses OIDC with two identities. The plan identity can only read and run what-if, and every pull request proves that by trying a real deployment that has to be refused. A deploy needs my approval. It checks that the image exists, deploys, runs the database migration as a job inside the VNet, smoke-tests from the internet, and then runs what-if again and fails if anything changed that shouldn't have.

Breaking it (90 s). I caused five incidents and worked each like on-call. Deleting the SQL DNS zone's VNet link made `/readyz` show SQL resolving to a public IP. A removed Key Vault role gave a 403 that named the API identity, which is authorization. A portal edit that pointed the app at the wrong client ID gave `CredentialUnavailableError` with no 403, which is authentication. Those two broke the same dependencies, and the error type told them apart in minutes. A PR that renamed a tag was denied by policy in its what-if, but the PR could still be merged, so I made the checks required. A keep-warm job kept the free database from ever pausing, which would have used up the month's free allowance in about 2.3 days.

Recovery and cost (30 s). Point-in-time restore with 0 rows lost, a deleted secret recovered from soft delete in 5.7 s, and a bad release rolled back through the pipeline. $1.68 in total, and about a third of that was the paid copy the restore needed.

Close (15 s). What I took from it: a guardrail you haven't tested is an assumption. Almost every incident found a gap in one of mine.

## 10-minute deep dive (pick by audience)
| Minutes | Topic | Show |
|---|---|---|
| 0-2 | Two stacks split by lifecycle; the network: subnets, NSGs, private endpoints, DNS zones; what my PC resolves vs. what the app resolves | README diagram, [network page](design/network-and-data.md), `scripts/Test-LarkPrivateDns.ps1` |
| 2-4 | Identity: groups for people, managed identities for workloads, OIDC for the pipeline, three custom roles | [pipeline page](design/pipeline.md), `identity/` |
| 4-6 | `deploy.yml` step by step: image check, migration job, smoke tests, the idempotency gate and its documented noise | [pipeline page](design/pipeline.md), [`m5-06`](evidence/m5-06-deploy-run3-pass.txt) |
| 6-9 | One incident in depth with its hypothesis table: INC-008 for identity people, INC-010 for cost or operations people, INC-006 for network people | [incident reports](incidents/README.md) |
| 9-10 | What I'd change for production | Below |

## Problems worth telling (situation, action, result)
| Story | What happened | What I did | Result |
|---|---|---|---|
| A test that didn't test what I meant | My "SQL public access is blocked" test used a SQL login, and SQL rejected the login type before it ever checked the network | Reran with a valid Entra token from a `lark-sql-admins` member, which gets as far as the network rule | Error 47073, "Deny Public Network Access is set to Yes". The first test only proved Entra-only auth ([network page](design/network-and-data.md)) |
| A fix that "didn't work" | What-if still showed drift after I fixed the VNet template | Checked the file that was actually deployed: it was the old one (6,291 bytes instead of 6,655) | Redeployed the right file and got `5 no change`. Now I verify what was deployed before I change the fix |
| An alert that didn't fire | 10 x HTTP 500 during a controlled outage; the 5xx metric alert stayed silent | Ruled out four hypotheses; the `Requests` metric had 2 of at least 15 requests, and the ingress log had all of them | Rebuilt it as a log search alert; on the repeat it fired 9 minutes after the failing requests finished ([INC-005](incidents/INC-005-5xx-metric-alert-did-not-fire.md)) |
| A teardown that lied | Teardown said the managed resource group was gone, but it had only been refused permission to check | `az group exists` prints nothing when refused, and my script treated anything but `true` as gone | Now it fails on any error, and the deploy identity got a one-action role to read groups ([INC-004](incidents/INC-004-teardown-false-positive-verification.md)) |
| A lock that blocked teardown | The `CanNotDelete` lock on Key Vault stopped the private endpoint delete | A lock covers child resources, and the endpoint's connection record is a child of the vault | Moved the lock to the database; Key Vault relies on soft delete and purge protection ([INC-002](incidents/INC-002-lock-blocks-private-endpoint-teardown.md)) |
| Authentication vs. authorization | INC-007 and INC-008 broke the same dependencies | Read the error: a 403 naming the caller vs. `CredentialUnavailableError` and no 403 | Told apart in minutes; both fixed through the normal deploy path ([INC-007](incidents/INC-007-api-identity-lost-key-vault-role.md), [INC-008](incidents/INC-008-portal-edit-changed-api-client-id.md)) |
| A guardrail that didn't block | Policy denied a PR's what-if, but the PR still said "Able to merge" | Made the checks required with a ruleset; removed the workflow's paths filter first, because a skipped required check stays Pending forever | The same PR then showed blocked ([INC-009](incidents/INC-009-policy-denied-pr-tag-rename.md)) |
| A change that cost money | A keep-warm job called `/readyz` every 5 minutes, and `/readyz` opens a SQL connection | Proved it with database metrics (about 1,468 vCore-seconds an hour), deleted the job to stop the drain, then fixed it in code | `minReplicas: 1` plus a required lint check against `/readyz` in `infra/`; the database paused 16.5 minutes after its last use while the API stayed up ([INC-010](incidents/INC-010-keepwarm-job-blocked-sql-auto-pause.md)) |

## Questions I expect

### Governance
**Q: Why did you assign policy at resource-group scope instead of the subscription?**
My subscription holds my other projects too. A subscription-wide rule requiring a `costCenter` tag would have denied their redeployments. Scoping it to the two Larkspur groups protected this project without breaking the others. In a real company that decision belongs to whoever owns the management group structure.

**Q: How do you know your policies work?**
I tested them with requests that should fail. An NSG without the tag was denied, one with the tag in `westus` was denied, and one with the tag in `eastus` was created and then deleted. Trying to turn SQL public access back on was denied with my custom message. The non-compliance messages show up in the deny error itself, so whoever hits the guardrail learns the rule from the error ([`m1-04`](evidence/m1-04-policy-tests.txt)).

**Q: What's `definitionVersion` and why did you set it?**
Azure versions built-in policy definitions now. If an assignment doesn't say which version, Azure stores `1.*.*`, and my template didn't declare it, so every what-if wanted to remove it. I moved to the API version that supports the property and pinned `1.*.*`. That fixed the drift, and it also means a breaking 2.x of a built-in can't change my guardrails without me knowing.

**Q: Where did you put resource locks, and why there?**
On the database only. I first locked the SQL server and Key Vault, but a lock covers child resources, and the private endpoint connection records are children of those resources, so teardown couldn't delete the endpoints. The lock belongs where the data is. Key Vault is protected by soft delete and purge protection instead ([INC-002](incidents/INC-002-lock-blocks-private-endpoint-teardown.md)).

### Networking
**Q: Why private endpoints instead of firewall rules or service endpoints?**
A firewall rule or service endpoint still leaves the service on its public endpoint. A private endpoint gives SQL a private IP in my VNet (10.60.1.5), so I could turn public access off completely. From the internet, SQL refuses even a valid Entra token with error 47073, and Key Vault answers `ForbiddenByConnection`.

**Q: How does the app find the private IP instead of the public one?**
Private DNS zones (`privatelink.database.windows.net` and `privatelink.vaultcore.azure.net`) linked to the VNet. Each private endpoint has a DNS zone group that writes its A record into the zone and removes it when the endpoint is deleted. My PC still resolves the public address, so I proved the private answer with a job that resolves the names from inside the VNet.

**Q: Do NSGs apply to private endpoints?**
Only if you turn it on. By default Azure ignores NSG rules for traffic to private endpoints. I set `privateEndpointNetworkPolicies` to `NetworkSecurityGroupEnabled` on the endpoint subnet, or my rules allowing only the app subnet on 1433 and 443 would have done nothing. I also added an explicit deny for the VNet at priority 4000, because the default `AllowVnetInBound` would let anything in the VNet reach the data path.

**Q: Walk me through INC-006.**
The 5xx alert emailed me, and `/readyz` returned 503 with SQL resolving to a public address and failing with "Deny Public Network Access". Key Vault was fine. That pointed at DNS for SQL only. The zone's VNet link had been deleted, so the app fell back to public DNS and SQL refused it. I fixed it by redeploying the app stack through the pipeline, which recreated the link, then verified from the internet and from inside the VNet. Lookups failed for 62 min 56 s. The lesson I wrote down: the 5xx alert auto-resolves when traffic stops, even if the cause is still there, so I close incidents on a verified check, not on the alert resolving ([INC-006](incidents/INC-006-sql-private-dns-link-deleted.md)).

**Q: SQL is in Central US and the app is in East US. Why?**
My subscription isn't allowed to create new SQL servers in East US and four other US regions. That's a standing limit that only a support request lifts. The private endpoint stays in my East US VNet and connects to the Central US server, and only `rg-lark-data` allows `centralus` in the location policy ([INC-001](incidents/INC-001-sql-region-restricted.md)).

### Identity and access
**Q: How does the app reach SQL without a password?**
A user-assigned managed identity. The app gets an Entra token for SQL and passes it to the ODBC driver. In the database, the identity is a contained user with SELECT on `dbo.Shipments` only. I created the user from its client ID (`WITH SID`), so the SQL server didn't need directory read permissions in Microsoft Graph.

**Q: Why user-assigned identities and not system-assigned?**
The app stack is rebuilt every session. A system-assigned identity would be a new identity every time, leaving stale database users and role assignments behind. The user-assigned identities live in the persistent resource group, so their client IDs never change. The migration also checks for a client ID mismatch and recreates the user if an identity is ever replaced.

**Q: How do you tell authentication from authorization?**
By the error. In INC-007, Key Vault returned a 403 naming my API's object ID. Azure knew exactly who it was and said no, so a role was missing: authorization. In INC-008 there was no 403, only `CredentialUnavailableError`. The app asked for an identity that isn't assigned to it, so no token was ever issued: authentication. Same broken dependency, different layer.

**Q: How long does an RBAC change take to apply?**
I measured it in INC-007: removing the role took effect within 1 min 44 s, and the new grant within 26 s. That's one measurement in my subscription, not a rule, but it's why I re-test after a role change instead of assuming it's live.

**Q: How does the pipeline authenticate to Azure?**
OIDC. GitHub issues a short-lived token for each job, and Entra ID trusts it based on its subject. `gh-lark-plan` trusts pull requests only. `gh-lark-deploy` trusts only the `production` environment, which needs my approval and allows only `main`. My repository uses GitHub's immutable subjects that include the owner and repository IDs, so a recreated repository with the same name can't reuse the trust. Both app registrations have 0 secrets and 0 certificates, and that was still true on 12-09-2026 ([check](evidence/check-2026-12-09.txt)).

**Q: Why custom roles?**
Contributor on the data tier would let the pipeline delete the database. Larkspur Data-Tier Integrator covers only what the app stack touches there: VNet links, DNS records, approving the endpoint connections, attaching the identities and pointing a diagnostic setting at `log-lark`. INC-003 showed I'd missed one: a diagnostic setting is also authorized on its destination, so the role needed `workspaces/sharedKeys/action` on the workspace ([INC-003](incidents/INC-003-pipeline-deploy-linked-scope-and-pending-delete.md)).

### Compute
**Q: Why Container Apps and not AKS or App Service?**
One small API needs VNet injection, a managed identity, jobs for migrations and drills, and to cost nothing when idle. Container Apps on the Consumption profile does all of that, and there's no cluster to run. App Service would also have worked for the API, but not as cleanly for the one-shot jobs inside the VNet.

**Q: Why do the probes call `/healthz` and not `/readyz`?**
`/readyz` checks SQL and Key Vault. A probe calling it every few seconds would stop the free database from ever pausing, and if a dependency failed, the platform would pull the only replica out of service, even for lookups that don't need that dependency. Drill B proved it: with the secret deleted, `/readyz` was 503 but shipment lookups still returned 200.

**Q: What does `minReplicas: 1` cost you?**
Nothing extra within the free grant during sessions, and it only exists while a session runs. It replaced the keep-warm job from INC-010. The API stays warm, and the database can still pause because nothing calls SQL when no one is using it.

### Pipeline and change management
**Q: What is idempotency, and how do you enforce it?**
Deploying the same code twice should change nothing. After every deploy the pipeline runs what-if again and fails on anything except documented noise. Each noise rule is in `scripts/whatif-drift.jq` with the reason it's safe. When the check found real drift on a new diagnostic setting, I fixed the template instead of adding a rule.

**Q: What are the limits of that check?**
It only runs at deploy time, and what-if can't resolve values that reference another resource group, so it shows the expression instead of the value. That's exactly how INC-008's wrong client ID hid: the filter drops values that start with `[reference(`. The smoke tests caught the impact, and my ops automation project now runs a drift check every 4 hours that compares the live client ID with the expected one.

**Q: How did you roll back a bad release?**
In Drill C I merged a query that read a column that doesn't exist. The unit tests don't touch SQL, so the PR was green. The deploy's smoke test caught it 55 s after it went live. I redeployed the last good image tag through the pipeline instead of reactivating the old revision, so `main`, the deployment and the idempotency check stayed the source of truth. Then a PR reverted the bad commit. Customers could see the bad release for 4 min 43 s ([`m7-07`](evidence/m7-07-drill-c.txt)).

**Q: What latent bug did you find in your own pipeline?**
`deploy.yml` found its image tag with `git log -1 -- app`. After a PR merge, that returns the branch commit, but the image is tagged with the merge commit, so deploy would look for an image that was never pushed. I proved it in a scratch repository and added `--first-parent`. The image check also stopped a deploy that started 30 s before the image finished pushing, before anything touched Azure, which is why that check runs first.

**Q: Why aren't deploys automatic on merge?**
The app stack is torn down after every session, so a push to `main` has nothing running to update. A session starts with `deploy` and ends with `teardown`, both behind my approval. In production I'd add a non-production environment that deploys on merge.

### Monitoring
**Q: Why did your 5xx metric alert miss the outage?**
The `Requests` platform metric recorded 2 of at least 15 requests that session. The alert evaluated correctly; the metric just didn't contain the failures. I couldn't find why it undercounts in Microsoft's documentation, so I record it as observed, not explained. My mistake was building an alert on a signal I hadn't checked against known traffic. `ContainerAppHTTPLogs`, the ingress's own request log, had every request, so the alert is now a log search alert on that table.

**Q: Why a 15-minute window checked every 5 minutes?**
A request's log row is stamped with when it started but arrives only after it finishes, and the failing requests took up to 200 seconds. A short window would miss them. Detection took about 7 to 11 minutes across my incidents.

**Q: How do you monitor cost?**
A $5 budget on all three resource groups, with emails at 50% and 100% of actual and at 100% of forecast. An alert on the free database's remaining vCore-seconds below 10,000, Microsoft's recommended 10%. And I named the Container Apps managed resource group, because under the default `ME_…` name my budget, which filters by resource group, wouldn't have seen its load balancer.

### Backup and recovery
**Q: What are RTO and RPO, and what did you measure?**
RPO is how much data you can lose; RTO is how long recovery takes. My point-in-time restore lost 0 rows: I restored to 2 seconds before the bad update, and all 10 marker rows I'd written beforehand were in the copy. The restore took 19 min 58 s. The whole recovery, from the incident to repaired data, took 61 min 22 s, and most of that was process time that a runbook with ready-made commands would cut ([`m7-05`](evidence/m7-05-drill-a-results.txt)).

**Q: Why restore to a copy instead of over the database?**
Azure SQL can't restore over an existing database. Swapping names would have replaced my free-tier database with a paid one and left the delete lock on the wrong database. So I restored to a copy, compared it with my baseline checksum, copied only the damaged values back, and deleted the copy. That's Microsoft's documented pattern for data recovery.

**Q: What about Key Vault?**
Soft delete for 7 days plus purge protection. In Drill B I deleted the API's secret. `/readyz` went to 503 while lookups kept working, and recovering it took 5.7 s and brought back the same version with the same fingerprint. The drill script only ever prints a 12-character SHA-256 fingerprint, never the value.

### Troubleshooting and judgment
**Q: Tell me about a time you were wrong.**
In the restore drill I read the timeline from `az monitor activity-log list` and put the restore at about 9.5 minutes. The command returns only 50 events by default, so I'd started from the wrong event. With `--max-events 500` the real request was 20 minutes earlier, and the restore took 19 min 58 s. I corrected the number in the docs and put the flag in my runbook's "commands I always get wrong" list.

**Q: How do you approach an incident you don't understand?**
Symptoms first, then a list of hypotheses, and I rule each one in or out with evidence before I touch anything. I also confirm the break is really in place before reading symptoms. In INC-006 my first symptom check showed everything healthy because I ran it before the link was actually deleted. I kept that in the evidence because it's a real mistake.

**Q: What would you do differently in production?**
A second approver, and Owner as a break-glass role instead of my everyday account. A non-production environment that deploys on merge. Multiple revision mode, so a release is smoke-tested at 0% traffic first. An outside-in availability test that doesn't touch SQL. A burn-rate alert for the database instead of only a floor. Geo-redundant backups and zone redundancy. And a scheduled drift check, which my ops automation project now does.

## Practice (answer out loud, without notes)
1. Draw the network from memory: subnets, NSG rules, endpoints, DNS zones.
2. Why is the lock on the database and not the server?
3. What would happen if the probes called `/readyz`?
4. Explain the difference between INC-007 and INC-008 in two sentences.
5. Why did the first teardown report success when it couldn't check?
6. Your 5xx alert didn't fire. What do you check first?
7. What does the guardrail job prove, and why isn't the role definition enough?
8. What's the RPO of your restore, and what took most of the RTO?

### Model answers
1. `vnet-lark` 10.60.0.0/16: `snet-aca` 10.60.0.0/27 for Container Apps and `snet-pe` 10.60.1.0/27 for the endpoints. The endpoint subnet's NSG allows only `snet-aca` on 1433 and 443 and denies the rest of the VNet at 4000. SQL is at 10.60.1.5 and Key Vault at 10.60.1.4, and two private zones linked to the VNet hold their A records.
2. Deleting a private endpoint deletes its connection record, which is a child of the server or vault, and a lock covers children. A server lock blocks teardown. The data is what needs protecting.
3. The free database would never get its 15 idle minutes, so it would never pause, and a failed dependency would take the only replica out of service even for requests that don't use it.
4. INC-007 was authorization: the identity signed in and Key Vault refused it with a 403 that named it. INC-008 was authentication: the app asked for an identity it doesn't have, so no token was issued and there was no 403.
5. The deploy identity couldn't read the managed group, `az group exists` printed nothing when refused, and my script treated anything but `true` as gone.
6. Whether the signal contains the failures. Compare the metric or log with requests I know I sent. That's what INC-005 came down to.
7. That `gh-lark-plan` really can't deploy, by trying and getting `deployments/write` refused. A role definition is what I meant; the refusal is what Azure actually does.
8. 0 rows. The restore was about 20 minutes; the rest of the 61 minutes was process: log latency, waiting for a log backup, checking, and a PC reboot.

## Honest limits
- It's a portfolio project for a fictional company. There were no real users, and I was the only operator and approver.
- I broke things on purpose, so I knew roughly where to look. I worked each incident as if I didn't, but I can't claim that's the same as a surprise outage.
- Some behavior is observed, not explained: why the `Requests` metric undercounted, the restored copy reporting no `minCapacity` or `autoPauseDelay` even though I passed both, and one write on that copy I couldn't attribute.
- The data-tier what-if gate is a manual check I do, not automation.

## AZ-104 objectives this covers
| Area | Where | AZ-104 domain |
|---|---|---|
| Entra groups, RBAC, custom roles, managed identities, OIDC federation | [Pipeline](design/pipeline.md), [API](design/container-apps-and-api.md), INC-007, INC-008 | Manage Azure identities and governance |
| Azure Policy, tags, locks, budgets | [Governance](design/governance.md), INC-002, INC-009 | Manage Azure identities and governance |
| VNets, subnets, NSGs, private endpoints, private DNS | [Network](design/network-and-data.md), INC-006 | Implement and manage virtual networking |
| Container Apps, jobs, revisions, scaling | [API](design/container-apps-and-api.md), [drills](design/recovery-drills.md), INC-010 | Deploy and manage Azure compute resources |
| Log Analytics, KQL, metric and log search alerts, workbooks, activity log | [Monitoring](design/observability.md), INC-005 | Monitor and maintain Azure resources |
| SQL point-in-time restore, Key Vault soft delete, release rollback | [Drills](design/recovery-drills.md) | Monitor and maintain Azure resources |
| SQL Database and Key Vault with Entra-only access | [Network, data and secrets](design/network-and-data.md) | Beyond AZ-104's storage focus |
| Bicep, what-if, GitHub Actions, required checks | Whole repository | Beyond AZ-104: infrastructure as code and CI/CD |
