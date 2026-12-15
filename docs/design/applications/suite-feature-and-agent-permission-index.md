# Traxler suite — feature sitemap and agent permission index

**Status:** Working index of agreed capabilities and proposed access controls, not a deployment inventory or grant of access. No inter-agent route is turned on by this document. Update the two registers together when a feature or permitted transaction changes. The ratified SOMS schedules and pilot limits remain in the [monitoring work package](email-domain-agent-work-package.md).

## Agent naming key

MOMS and SOMS are **applications**. The agent plan defines three distinct roles for this workflow, none deployed by this design:

| Agent role | Home | What it answers |
| --- | --- | --- |
| **MOMS Marketing Manager** | MOMS | Website design and SEO, and approved cross-department queries on behalf of Traxler staff. |
| **SOMS NOC Agent** | SOMS · Network Operations | Public availability, hosting and backup coverage. |
| **SOMS SOC Agent** | SOMS · Security Operations | Website integrity and security findings, with separate permissions. |

For the pilot, **Backup Coverage** and **Website Uptime** go from the **MOMS Marketing Manager** to the **SOMS NOC Agent**. Neither routes to the **SOMS SOC Agent**. Both start off.

## 1. Feature sitemap: what we can do and where it belongs

| Feature or function | Application and location | Authoritative record / scope |
| --- | --- | --- |
| Ask about a selected customer or site | Traxler portal → Ask Traxler; internal MOMS chat for marketing workflows | The conversation keeps the authorized context; it does not own operational records. |
| Website uptime and expected content | SOMS NOC → Monitoring → Websites | External HTTP status, redirects, expected content, observed failure/recovery; 15-minute schedule in the design. |
| Website archive and public changes | SOMS NOC → Monitoring → Websites → Archive | Dated replay and change history, at least daily. Traxler-controlled storage. Separate from restorable backups. |
| Website performance, visitor journeys, public service endpoints | SOMS NOC → Monitoring | Timing, approved page/form checks and endpoint reachability. Form submissions require an approved test destination. |
| Public DNS, mail DNS, domain and TLS, mail delivery | SOMS NOC → Monitoring → Domains | Public and mail DNS history at least daily; known-selector DKIM only. Domain/TLS continuity and synthetic mail delivery are separate checks. DNS settings are not proof of delivery. |
| Monitor health and alert routing | SOMS NOC → Monitoring → Check History / Alert Rules | Due vs. run, last verified observation, unknown/missed status, and configurable destinations. Pilot records only, no delivery or auto-ticketing. |
| Site hosting and backup coverage | SOMS NOC → Managed Websites → Monitoring / Daily Backup History | Hosting system produces nightly files-plus-database copies off-host. SOMS records coverage, retention, last backup, and last verified restore separately. |
| Microsoft 365 connected inventory | SOMS SecOps → Monitors → Connected Inventory | Read-only tenant inventory and change evidence; start with Enterprise Applications. |
| Hosted website integrity and security | SOMS SecOps → Monitors → Hosted Website Integrity | Restricted file-change evidence, scanner findings and incident review. Human-authorized cleanup only. |
| Website design and SEO | MOMS → Website & SEO | Page and authorized source comparisons, design drafts, technical SEO recommendations, approved changes and performance tracking. Paid media is a separate optional service; spend requires approval. |
| Ticket, radar item, project, time or handoff | WAYWO → Service Desk / Work / Projects / Time | Work, ownership, time, and status. **Create ticket / Add to existing** from every authorized SOMS record. Time Nanny captures proposed time; Time Sentiment reviews confirmed effort against approved goals. |
| Policies, service commitments, audits and evidence | ITOMS → Governance / Audit Readiness | Approved policy, control, scope, risks, commitments and selected evidence links. Not a raw SOC or monitoring feed. |
| Internal operations and roles | WAYWO → Operations / Projects; restricted role and workforce register for Linda | Operational work and approved staffing/role decisions stay distinct. Mark the workforce register runtime as unassigned until selected. |
| Sales, accounting, executive review | Approved CRM/accounting systems; CEO Desk for unresolved decisions | Sales and Accounting are defined seats; don't assume they are portal modules or that raw records can be shared. CEO Desk gets authorized summaries, not unrestricted access. |
| Software and client website implementation | Development workflow → GitHub / Codex / staging | Development manager scopes; developer implements; independent QA reviews; human release owner approves. Client repo and environment remain separately scoped. |

**Runtime split:** The portal and module UIs are web applications. Scheduled checks run in Traxler-controlled workers, not OpenAI; external checks run outside the hosting network. Hosted backup and security tools collect separate evidence. MOMS, SOMS, WAYWO and ITOMS each enforce their own access and own their records. Track environment, live URL, owner and release state separately from the feature map; don't infer a live instance from a design path.

## Company selection and portfolio view

Use the same MOMS and SOMS interfaces for Traxler's own operations and work Traxler provides to customers. Carry three distinct facts: the company/site the work is about, the provider performing it, and the viewer or agent's authorized scope. A Traxler-prefixed record describes Traxler's own work or assets; provider authorship alone does not make a customer record internal to Traxler.

- **One sign-in, explicit company and site.** Show the active company and site in the work view and chat. Internal Traxler staff can switch across separately authorized customer companies; customer-facing access is not part of this rollout.
- **Portfolio is a view, not a permission.** A single authorized customer contact can be eligible to see multiple related companies in one view. Group only authorized companies; do not infer entitlement from common ownership, a vendor relationship, or a shared domain name. Per-company and per-site permission checks still apply to each result, total, and action. No new canonical object type or relationship is declared here.
- **Same interface, different authorized records.** A portfolio summary shows which allowed company or site needs attention. Drilling into a company shows the same site experience with its own monitoring, backup, marketing, and ticket records. Apply the existing permission checks to links and exports; do not include restricted evidence in a roll-up.
- **Switching resets scope.** Recheck authorization and do not reuse a previous company's data, pending action, or chat tool context as evidence for the newly selected company. Portfolio-wide questions must be explicit and limited to eligible companies. The existing inter-agent pilot stays off by default, single-site and read-only.
- **Design test:** Give a sample owner access to two fictional sister companies, and give an agency access to just one. The owner can switch or see the permitted roll-up. The agency cannot see totals, search results, backup details, or ticket links for the other company. Revoke one grant and verify it disappears without moving or duplicating records.

### Sample portfolio — fictional data

**Harbor Group** is an example portfolio, not a third company. Traxler is the service provider for both sites. Values below are fixture data, not live measurements or access grants.

| Company selected | Site | SOMS work view | MOMS work view |
| --- | --- | --- | --- |
| Harbor Fabrication | fabrication.example | Up; last successful off-host backup covered files and database; last verified restore Dec. 1. | Review draft title for the services page. |
| Harbor Field Services | field-services.example | Uptime unknown because the latest check was missed; last backup partial (database not confirmed). | Contact page improvement waiting for review. |
| Traxler internal (outside Harbor portfolio) | traxler-internal.example | Up; last backup status unknown in this fixture. | Internal homepage review. |

| Viewer | What the selector and roll-up show |
| --- | --- |
| Traxler operator with explicit grants for all three | Can switch between both client companies and its own internal company. Harbor portfolio roll-up still includes only the two Harbor rows; Traxler internal is not a third Harbor company. |
| Harbor owner with access to both daughter companies (future customer view) | Sees two eligible companies and one monitoring/backup attention item in the sample roll-up; can open either site. |
| Agency with access only to Harbor Fabrication (future customer view) | Sees Harbor Fabrication only; the other company is absent from the selector, totals, search and linked records. |

**Expected handoff:** A Traxler operator selects Harbor Fabrication in MOMS and asks about backups. With the sample read-only route enabled in a test only, NOC returns Fabrication's scoped backup facts. Switching to Harbor Field Services must not reuse the first answer or treat a partial backup as complete. Turning the route off leaves the site views available to authorized users but blocks the cross-agent query.

## 2. Agent access: allow a named transaction, not department access

Each row is a **directional permission** with its own on/off switch. All rows are **off by default**. Only the two read-only examples below are in scope for the initial internal pilot; the rest are future reference, not rollout candidates. No raw SOC logs, server paths or backup artifacts are returned by these summary permissions.

| Caller → responder | Topic switch and allowed question | Result allowed when enabled |
| --- | --- | --- |
| MOMS Marketing Manager → SOMS NOC Agent | **Website availability:** What happened and when? | Observation window, status, coverage gaps, approved source links. |
| MOMS Marketing Manager → SOMS NOC Agent | **Backup coverage:** What ran, what exists, and what was restore-tested? | Last successful files/database backup, off-host status, retained copy count if verified, current coverage and last restore test. |
| MOMS Marketing Manager → SOMS NOC Agent | **Public DNS changes:** What changed in this period? | Recorded before/after public values and coverage; “no observed changes” only over the covered interval. |
| MOMS Marketing Manager → SOMS SOC Agent | **Website security status:** What can staff know about this finding? | Authorized status or summary with uncertainty; no raw findings unless separately authorized and deliberately shared. |
| SOMS NOC / SOC → ITOMS | **Applicable policy or service commitment** | Approved, versioned instruction or target applicable to that site; this does not approve action. |
| MOMS / SOMS → WAYWO | **Related work lookup** | Authorized ticket or project references. Create/attach is a separate, explicit human action, not a query side effect. |

### Controls and safeguards

- **Two switches must agree:** Enable a topic on each participating agent (outbound for the requester, inbound for the responder) **and** enable that exact caller → responder → topic route. A global or per-route pause takes precedence. Treat each direction as a separate grant; disabling backup queries leaves DNS queries unchanged.
- **Configure the grant:** Name the approved operation, tenant/company/site, permitted staff roles, data fields, maximum lookback, audience, and accountable owner. Internal only for this rollout. No wildcard tools, inherited department access, or shared admin credentials. Changes are logged and reversible.
- **Enforce in the apps, not the prompt:** Check the staff member and calling agent at request time; validate returned fields and source links before displaying them. Unknown, not configured, denied, and no observed change are different results. Read permissions never imply the ability to modify DNS, restore a site, send a notice, or open tickets automatically.
- **Stop recursive calls:** For the initial design, the originating agent may call the approved department once per topic, with a small total call and time budget. A responding department can read its own approved records but **cannot delegate onward** in that request. Reject repeated route/topic/site calls for the same request ID; use a finite timeout and report missing answers rather than looping. Record the originator, route, topic, scope, time and outcome in the audit trail.
- **Example:** Traxler staff ask MOMS for one customer's site summary. MOMS may ask NOC about backup history and DNS, plus SOC about security status if enabled and relevant. It distinguishes the number of successful backup runs from the number of copies retained and from restore verification. Sample claims such as “32 retained copies” or “no observed DNS changes in 30 days” must come from the records, never from an example or missing data. See the [Managed Website SOP](managed-website-operations-sop.md).

### Route lifecycle in settings

Use a shared permission registry rather than hard-coding the first two routes as the only choices. Each approved operation gets its own entry with a source, destination, topic, allowed fields, site scope and owner. Settings distinguishes **mapped / not built**, **available / off**, and **enabled for an approved scope**. Build and expose both pilot routes in settings at launch, with delivery and execution off by default; administrators can review and configure them without enabling them. Future topics can be added as separately implemented and tested capabilities, not unlocked by a wildcard grant or a change to an agent prompt. Every new route inherits default deny, the same audience checks and the one-hop limit.

### Initial internal pilot: two read-only routes

1. **MOMS Marketing Manager → SOMS NOC Agent · Backup coverage:** Return last verified successful backup time, files/database coverage, off-host status and last restore test (or unknown).
2. **MOMS Marketing Manager → SOMS NOC Agent · Website uptime:** Return latest observed public status, check time and monitoring coverage for that customer site (or unknown).

Use one authorized test site and named Traxler staff. No raw logs, backup files, security queries, DNS queries, writes, ticket creation, notifications, or onward agent calls. Both routes start disabled and can be turned on individually for the test, then revoked individually. Verify unrelated customer sites are denied and disabling one topic doesn't affect the other. Nothing is live by virtue of this design update.

## End-user portal intake for DNS and domain access

**Ratified design direction, 2026-12-14.** This is a product workflow decision, not approved customer policy, a permission grant, or a deployment. The shared **End-User Portal → Requests → New Request → DNS or Domain Access** is the intake surface for authorized internal staff, customer employees, and scoped vendors. Show only companies and Internet Domain assets (OBJ-IDN-0001) they may submit for, and only requester-facing status and follow-up. The portal is an interface, not a separate product or system of record.

- **Portal:** preserve the original ask and capture structured justification: requester, company, domain, requested scope, desired outcome, reason, duration/review date, service dependencies, whether the existing operator can do it, and optional supporting material. Show conditional inputs for the exact DNS change or the requested delegated access. Missing required execution details mean **Needs information**, not ready for approval.
- **ITOMS:** the applicable, versioned policy determines who can request and decide, under what scope, whether delegation is permitted, and whether another approval is required. DNS change approval and a request for access are distinguishable decisions; the form does not invent a blanket grant or ban. An absent applicable rule goes to the policy owner.
- **WAYWO:** retain one linked work record for intake, policy reference, decisions, authorized scope, named operator, window, baseline, rollback and outcome. Scope changes return for review. Keep restricted notes and provider evidence out of the requester view.
- **SOMS:** link independent observations and service verification. Compare record, value and timing to planned scope; unmatched drift is unexplained pending review. No live monitoring schedule or automatic remediation changes are made by this design.

**Illustrative Zero/Six request, not a submission:** An external web vendor asks for the entire account. The questionnaire identifies a temporary landing page and a possible single A-record update. The hostname and new IP are unconfirmed. Verify web and mail dependencies before approval, even if MX settings are untouched. A transfer, an ongoing hosting engagement, or broader delegated access is not implied by the one-record request.

## SOMS SecOps — workflow-first sketch

**Proposed layout, not a build or deployment.** SecOps is the SOMS workspace; the SOMS SOC Agent monitors and reviews within it. Keep the selected company and tenant visible on every screen.

```text
SOMS / SecOps                        Company ▸ Tenant
-----------------------------------------------------
Workflow   | Pick up: What needs review?  → Open item
           | Pick a part: Monitors · Findings · Investigations
Monitors   | Connected Inventory · Hosted Website Integrity
Findings   | Flagged changes with evidence and review status
Investigations | Related findings, verified facts and linked work
Settings   | Connections, monitor schedules and alert delivery
```

**Workflow opens first, not Dashboard.** Open an item to see why it needs attention, the supporting record, and the next available step. You can also jump straight to any monitor. Not every observation becomes a finding, and not every finding needs a ticket.

**Same layout for every monitor:** current state, change history, last run and run history, and items needing review. A missed run means current state is unknown, not “no change.”

**First monitor:** `SOMS → SecOps → Monitors → Connected Inventory → Microsoft 365`. Start with a read-only Enterprise Applications list. App Registrations and Devices are separate views to add later, not part of the initial list. Treat the first inventory as a baseline. For example: a new app permission appears in Change History; a review rule may route it to Findings; the reviewer opens the source evidence and can create or add to a WAYWO ticket if follow-up is needed. A grant shows what the app can access, not what it actually accessed.

SOMS owns monitoring and evidence, ITOMS sets policy, and WAYWO tracks follow-up. No new canonical objects, scheduled jobs, notifications, automatic tickets, changes to access, or remediation are enabled by this sketch.
