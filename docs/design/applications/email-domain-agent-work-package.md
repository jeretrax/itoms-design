# Domain Monitoring: first engineering work package

**Reference:** Domain Monitoring / first slice  
**Status:** Draft for design review. Product owner agreed to begin the scoped design and fixture prototype on 2026-12-12. Live release or canonical schema changes are not approved by this package.  
**Design baseline:** Linked sources below; pin the accepted design commit before live implementation.

## Objective and boundaries

Domain Monitoring is the first module of **SOMS (Systems Operations Management System)**, with Domain Monitor as the agent identity and Toolbox and Monitored Domains as its views. SOMS is the operational home of the dashboard, worker, monitoring history, and alerts. This supersedes the earlier proposal to put the technician interface inside ITOMS; the existing canonical Control Monitoring and Email & Domain Security designs remain references to reconcile, not retroactive deployment authority.

- **SOMS:** Infrastructure Operations (NOC) and Security Operations (SOC) are separate workspaces inside one system. Use shared source and asset identifiers, separate queues, permissions and response procedures, and explicit handoffs or holds when containment and restoration conflict. Datto RMM remains in place; replacement and endpoint write actions are out of scope.
- **ITOMS:** Owns governance, policies, procedures, documentation, risk/control reviews, and executive reporting. Receives authorized summaries and explicitly selected evidence for governance. **SOC alerts, the SOC queue, and raw operational telemetry are not surfaced in ITOMS.** Do not mirror the alert feed as ITOMS attention items or executive notifications.
- **WAYWO:** Owns technician work items, handoffs and labor. Links back to the authorized SOMS source rather than copying the raw evidence.

Use shared canonical customer/domain identifiers and tenant context; do not create new canonical object types or duplicate registries. Current application code remains in its existing draft branch until the SOMS runtime home and repository decision are approved.

## Canonical design sources

- [Email & Domain Security](email-domain-security.md), [Control Monitoring](../control-monitoring-architecture.md), [GRC](../grc-architecture.md).
- [Effective Context](../context-architecture.md), [Work Architecture](../work-architecture.md), [Asset Architecture](../asset-architecture.md) and [Information Guard, Channels and Connectors](../system-settings-architecture.md).
- [Design Register](../12-ITOMS_DESIGN_REGISTER.md) and [implementation governance](../design-to-implementation-governance.md).

Reuse Internet Domain OBJ-IDN-0001, Company OBJ-CMP-0001, Observation OBJ-OBS-0001, Evidence OBJ-EVD-0001, Finding OBJ-FND-0001, Case OBJ-CAS-0001, Policy OBJ-POL-0001, Control OBJ-CTL-0001 and Assessment OBJ-ASM-0001. Distinguish canonical IDs from tenant-scoped record IDs. An incident is a classified Case.

## Required behavior

1. **Toolbox:** Enter an approved domain, choose a check and Run Now. Show record data, source, observed UTC time, detailed verdict, and a copyable raw result. Initial rule families: MX, SPF, known DKIM selector, DMARC, and observed authoritative/recursive DNS answers (with TTL when supplied). No selector is not proof of absent DKIM; missing answers, timeout and confirmed absence are different. One-off lookups do not create durable evidence until explicitly saved.
2. **Monitored Domains:** Enroll against an existing authorized Internet Domain; set cadence and timezone; pause, resume or Run Now. Display last attempt, last success and next run separately. Manual and scheduled runs share the same collection/evaluation pipeline and versioned profile. Append dated observations for enrolled checks; preserve before/after and alert only when policy warrants it. Report last old / first new observation and never infer an exact edit time from polling. Pause blocks future scheduled enqueue, not explicitly authorized manual runs. Queue replay uses a stable scheduled occurrence key, without duplicate evidence or findings.
3. **Use this result:** Preview the saved observation, manual note, tenant, destination and effect. Save one attributable evidence record with an immutable link. Attach that reference to an existing SOMS investigation or, as a separate explicit action, share selected evidence with an existing ITOMS governance review or Assessment and its relevant Control or Policy. Draft operational findings for review in SOMS only. Link to an existing WAYWO work item or prepare a draft with an owner and next action. No auto-incident, policy edit, control attestation, customer notification, or labor entry. Verify same-tenant destination and permission independently; replays must not duplicate links.
4. **Recheck:** Use the same domain/check to append new evidence. Link prior evidence rather than rewriting it. Verified result updates the review context but never silently closes a Case or marks a Policy compliant.
5. **Channels:** One application service and tool authorization model. Web and later email/Teams are separate policy boundaries, with separate technical connectors. Internal chat, verified email reply and Teams mention can call explain, history, recheck or schedule recheck subject to authorization and audience. Thread metadata is context, not identity. Only permitted context enters model calls; deterministic evaluators own verdicts.

## SOMS public-facing monitor catalog — scope ratified 2026-12-14

The product owner confirmed the list below as the SOMS NOC public-facing monitoring scope. Ratification covers the catalog and pilot behavior, not deployment or approval to execute additional live checks. This section governs the collection-only pilot where older text describes future alerting or notification behavior. It expands the roadmap, not the existing DNS engineering slice. No new canonical object types are introduced.

| Type | Monitor | Record in SOMS |
| --- | --- | --- |
| Web availability | Website uptime, every 15 minutes | External HTTPS status, redirect and final URL, expected content, and check time. A maintenance page returning 200 is not a pass. |
| Web history | Website Archive / Website Downloader | Dated, replayable public captures in Traxler-controlled storage; partial or failed capture shown explicitly. Separate schedule, at least daily. Scheduled Browsertrix collector, internal ReplayWeb.page viewer. |
| Web performance | Website performance | Response latency, browser page-load timing where measured, and trends against an explicit baseline. |
| Web function | Visitor journeys | Approved key pages and controlled form test through to the approved receiving inbox or CRM. A browser success screen is not proof of receipt. |
| Web change | Unexpected public changes | At least daily: redirect or content changes, visible spam or defacement indicators, linked to the source capture; not a malware verdict. |
| Domain infrastructure | Public DNS | At least daily: observed A/AAAA, CNAME and NS answers as applicable, TTL when available, and before/after values. |
| Domain infrastructure | Domain and TLS continuity | Verified domain expiration where available, certificate expiry and hostname match. Unknown or unavailable dates stay unknown. |
| Mail configuration | Domain Monitoring: mail DNS | At least daily: MX, SPF, DKIM for configured selectors, and DMARC; retain observed values and changes. Query each known, configured DKIM selector daily. If no selector is configured, record DKIM as not checked, not missing; retain successful answers, confirmed absence, and query failure distinctly. |
| Mail function | Mail delivery | Approved test mailboxes and observed receipt; a separate check from DNS. |
| Public services | Public endpoints | Reachability of approved customer portal, hosted application, or VPN service endpoints; not proof of login or downstream function. |
| Monitoring coverage | Monitor health | Scheduled time, attempt, last success, next due time and passed/failed/partial/missed outcomes. Missed or incomplete observations cannot count as healthy. |

**Pilot behavior:** Start with internal and authorized customer domains, website uptime, and public/mail DNS history. Store all scheduled results as scoped SOMS history; preserve observed values, timestamps, check identity and version, and last successful observation. Report check coverage alongside pass rate, and first observed failure and verified recovery without inferring exact onset between checks. Website uptime stays on its 15-minute schedule. Schedule public DNS (including mail DNS), website archive capture, and website change review at least daily. Run change review after the capture is available; if it fails or is partial, record the coverage gap, not an unchanged verdict. The scheduled jobs may record whether an alert rule matched, but do not send notifications or create tickets during the collection-only pilot. Other cadences remain configurable; no 15-minute cadence is implied except website uptime. Planned additional checks need bounded work packages and authorized inputs before activation.

**Runtime:** The collector runs in Traxler-controlled containers. Initial web and DNS probes run from an external vantage point, outside the network that hosts the monitored sites, against approved public targets. They initiate outbound requests only and need no public inbound listener, customer credentials, private-network access, or inbox access. Mail delivery verification is a later, separately authorized test workflow. Persist observations and capture references in authorized SOMS storage, not in the chat interface.

**Handoffs:** The runtime schedules and performs checks without AI. The existing SOMS NOC agent reviews coverage and exceptions; no new agent deployment. Each saved record supports authorized manual **Create WAYWO ticket** or **Add to existing ticket** with the original source reference; no copying restricted evidence or automatic ticket creation. Record results in SOMS only for now. SOMS → Monitoring → Alert Rules stores threshold, confirmation and recovery rules plus zero or more configured delivery destinations per alert (for example email, Teams, Slack when connected). No default delivery channel is required. Alert settings do not stop scheduled collection or alter ticketing permissions. Keep all delivery, automatic escalation, and automatic ticket creation disabled during the collection-only pilot. This update neither applies a migration nor activates a schedule.

## Ratified SOMS NOC website operations view — 2026-12-14

**Purpose:** Make website health and backup coverage easy to see, reference, and query. Schedule collection and preserve results, not fixes. This is a NOC reporting requirement, not a production rollout or a change to the previously ratified public-facing monitor cadences.

- **One view per enrolled site.** Identify the company and site at the top. Show current observed website health, when the last external check ran, and backup coverage at a glance. Keep **Monitoring History** and **Backup History** separately labeled within the same view, with a shared site and date context.
- **Monitoring History.** Show status, timing, source, expected versus observed response, and links to original check results and dated captures. Show missed and partial checks explicitly; unknown does not mean healthy.
- **Daily Backup History.** Show scheduled and actual run time, files and database coverage, off-host copy status, and last verified isolated restore date. Distinguish **backup completed**, **restore verified**, **partial/stale**, and **unknown**. A public capture is not a backup. Link authorized job and restore-test records; never expose backup contents or credentials from this view.
- **Query and reference.** Search and filter by company, site, date range, and result. Give each saved observation and backup record a durable source link. Authorized people and the NOC agent may ask, for example, “Show the last seven days of website checks and nightly backups for this site” or “When did we last verify a restore?” Answers cite the underlying records and call out gaps. Authorized users can manually create or add to a WAYWO ticket from each record; no automatic tickets or notifications in this phase.
- **Scope boundary.** NOC owns monitoring, backup coverage and the read-only site view. Restricted security findings and manual cleanup remain in the [separate SOC rollout plan](hosted-website-integrity-rollout.md). No automatic repair, malware removal, production restore, or configuration change is part of this ratification. Private production evidence requires scoped authorization and is not copied into public monitoring.

**Acceptance:** From one site view, find yesterday's uptime observations and last night's backup, open both source records, and answer when a restore was last verified. A missing check, a files-only backup, and an untested restore must be distinguishable without reading raw logs.

## Implementation surfaces and dependencies

Reuse the WAYWO interaction and Entra sign-in patterns, not its data/schema or runtime identity. Target a SOMS API and worker for operational monitoring, with scoped ITOMS evidence and WAYWO work contracts. Use server-authorized Postgres writes; use tenant isolation and least-privilege identities. First commit is a synthetic, in-memory browser prototype within the application repo. It does not provision Azure or call DNS, Postgres, Microsoft 365 or WAYWO. Next build slices: verified DNS collector + persisted run history; scheduler and monitor health; approved real evidence/work link APIs; channel adapters. Use configured retention and Information Guard review before ingesting message content or reports. DMARC aggregate reports follow the DNS slice; out of scope now: mailbox reading for evidence, real test messages, active SMTP probes, auto DNS changes, generalized monitoring and live deployment.

## Acceptance criteria and evidence

- Same fixture gives the same verdict in Toolbox and the monitored view. Confirm raw output and last-success behavior; failure is visible and not rendered as unchanged. Test stable run identity and duplicate-link prevention with an isolated fixture.
- A manually saved SPF observation links once to each synthetic destination and survives recheck as historical evidence. Record a cross-tenant rejection expectation for every eventual real handler. No production writes or external calls in the prototype.
- A synthetic SOC alert appears in the SOMS Security Operations workspace and never in an ITOMS alert view, executive notification, or feed. Sharing selected evidence or a summary produces a governance reference only; raw or restricted details are not copied. A WAYWO work link is explicit and authorized.
- Before live release, use throwaway Postgres with the intended non-owner role and two customer scopes in one identity directory. Verify pooled tenant context does not leak, view-only callers cannot run or schedule, paused jobs cannot begin on stale delivery, and a failure does not overwrite the last successful result. Concurrent replay must yield one stored run; specify whether collection itself must occur only once before enabling a real scheduler. Verify retention and each destination authorization.

## Open gates, risks and escalation

Resolve exact run retention, policy-driven alert thresholds, canonical evidence and case/assessment references, WAYWO API identity/write contract, tenant boundaries, and the SOMS runtime repository before real writes. The platform placement changes a durable architecture boundary; reconcile the design register and prepare an ADR before merge or live wiring. This draft does not rename or move repositories, apply migrations, or change runtime behavior. External input is untrusted. Fix design gaps in the canonical register before expanding scope; do not invent canonical fields or infer coverage from sample data. No real service deployment implied. Prototype acceptance and build evidence go in the linked application review.
