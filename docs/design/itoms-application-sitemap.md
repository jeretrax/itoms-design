# ITOMS application sitemap

**File:** `itoms-application-sitemap.md`  
**Baseline:** [Staff pilot](https://itoms-pilot.orangedune-cbc33dc5.southcentralus.azurecontainerapps.io/) · [last verified deployed build](https://github.com/jeretrax/itoms/commit/7fe3745cfd4f2815e6b6efe6fdce362f29491911)

The tree follows the pilot sidebar order and places future items where you would expect to find them. Indented items are pages, tabs, panels, or actions, not necessarily separate URLs. **Unmarked** items are in the pilot; **(Draft, not live)** means implemented in [PR #2](https://github.com/jeretrax/itoms/pull/2); **(Proposed)** means wanted but not built. Status labels apply to the branch below them unless noted. Pilot records are fictional.

## Navigation tree

- **ITOMS**
  - **Header / workspace selectors**
    - **Company → Site → Scope**: switch between assigned contexts. Scope is site-wide or a department where available.
    - The selection applies to the current view; it does not grant access.
  - **Main-page Overview panels (Draft, not live)**: explain what you are looking at and what you can get from each main page.
  - **Workspaces**
    - **Overview**
      - **Welcome to ITOMS**: choose a company/site, start a framework plan, and record a first assessment.
      - **What needs attention**: resource count, access reviews, and evidence bundle count.
    - **Inventory & Services**
      - **Resources at this site**: resource, parent system or service, type, and owner.
    - **Resource Access Manager**
      - **Resources**: search and filter the Resource Access Map; pick and reorder columns; view an access summary or export CSV.
        - **Resource details**: review intended access and sample observed access separately.
        - **Intended access**: record the person/group, access level, approver, reason, and expiry; review assignment revisions. Does not change real permissions.
      - **Access Map label (Draft, not live)**: renames the existing Resources tab.
      - **Manage Resources (Draft, not live)**: list, add, and edit resources, including path or URL, purpose, owner, custodian, asset ID, related groups, sensitivity, and lifecycle. Resource metadata history stays separate from defined-access history.
      - **People & Groups**: browse intended recipients and their assigned resources; not a directory of group membership.
      - **Access Level Catalog**: None, Read, Read/write, Member, and Admin.
    - **Company Adoptions**
      - **Framework Plans**: expand a started plan into its requirements and open its readiness dashboard.
      - **Individual Adoptions**: see standalone adopted policies or safeguards without creating a one-item framework plan.
    - **Catalog**
      - **Frameworks** (default), **Requirements**, **Policies**, **Controls**: browse by type or search across all types.
      - **Item details**: inspect related definitions and start a framework plan or record an individual adoption where offered.
    - **GRC & Evidence**
      - **Audit question register**: choose a sample audit and review its questions, evidence requests, and assessment status.
      - **Evidence bundles**: record sample metadata or an approved reference; link one bundle to multiple questions. The pilot does not store attachment contents.
      - **Record an assessment**: save an outcome and rationale separately from evidence.
      - **Findings & Remediation (Proposed)**: document assessed gaps and decide whether to accept, defer, or reject each proposed fix. Link accepted work to an initiative, WAYWO project/task, or other delivery record as appropriate. Completion does not change verified posture without supported reassessment.
    - **Risk Register**
      - **Risk index → Risk details**: create or revise risks, record ownership and ratings, and see decision history.
      - **Treatment and review**: record decisions, approval rationale, status, and follow-up.
    - **Compliance Plans**
      - **CMMC Level 1 practice checklist**: set a sample boundary and owner, see 15 baseline requirements, and work through suggested policies and sample evidence. This browser-local walkthrough is separate from the saved Government Contractor plans.
    - **Government Contractor**
      - **Starter plans**: CMMC Level 1, CMMC Level 2 reference, ITAR intake, DFARS/NIST intake, contract/subcontract obligations, and custom readiness.
      - **Plan dashboard**: verified requirements, policy coverage, evidence on file, and due dates; link directly to the scoped plan.
      - **Requirement details**: define applicability, boundary, owner and evidence due date; link policies and evidence; save a dated assessment.
      - **Policies & acknowledgements**: adopt versions, select sample audiences, and record acknowledgements. A site may offer a specific policy version to a department without sharing its evidence or approval status.
    - **Initiatives & Projects (Proposed)**
      - **Initiative portfolio**: see strategic and operational improvements by company, sponsor, stage, priority, and target outcome.
        - **Initiative brief**: capture why it matters, the sponsor and accountable owner, scope, success criteria, budget link, and decisions. A company goal can have several initiatives. Under an initiative, approved charters authorize defined bodies of work. Standalone support work does not require a full chain.
      - **Charters**: define the proposed mandate, accountable lead or team, scope, resource commitments, and escalation. Only the approved, active version grants the recorded authority. A charter may authorize several projects. See the [Goal-to-Work Traceability Chain](goal-to-work-traceability-chain.md).
      - **Project proposals & approvals**: draft a bounded project under its governing charter with business objective, deliverables, scope, dependencies, estimated effort and cost, proposed delivery lead, and teams or capacity needed. Submit, approve, defer, or reject; retain the decision, approver, and rationale.
        - **Initial resource assignment**: designate the accountable delivery lead or team and approve the intended staffing or capacity commitment in ITOMS. This is not a technician dispatch or a timesheet assignment.
        - **WAYWO handoff**: once approved, link or hand off the approved scope, owner, resource commitment, and budget baseline to one WAYWO execution project. WAYWO owns detailed staffing and scheduling, task assignments, time, and day-to-day execution. A manual link works before integration exists.
        - **Project oversight**: show status, milestones, material changes awaiting approval, and links to the execution record. Major changes to the approved scope, budget, or resource commitment return to ITOMS for a decision; routine replanning stays in WAYWO.
    - **Service Commitments (Proposed)**
      - **Company and site service scope**: see what was promised, who is accountable, which capabilities are included, and where exceptions apply. Link relevant commitments to evidence, reviews, or proposed work without turning ITOMS into a service desk.
    - **Budget Management (Proposed)**
      - **Budget overview**: see proposed, approved, committed, and actual IT spend side by side; flag remaining budget and variances.
      - **Budgets**: create a budget by company and fiscal period, with optional site or department scope. Support annual budgets and one-time initiatives.
        - **Line items**: capture category, owner, estimate, and target date; distinguish one-time from recurring costs.
        - **Why this spend**: link a line to a resource, service, initiative, risk, or compliance requirement.
        - **Approval and changes**: record decisions and rationale; preserve the approved baseline when forecasts or amounts change.
      - **Budget reports**: summarize by company, site, or department and show what needs approval or is over budget.
      - **Product boundary**: ITOMS is for IT budget planning and oversight. Accounting remains the source for posted expenses; WAYWO keeps work tickets and labor budgets. Start with manual entries; integrations are not part of this proposal.
    - **Reports**
      - **My Plans**: compare your accessible plans across companies, sites, and departments. Review verified percentages, assessment statuses, policy coverage, evidence coverage and next proof due; open each plan dashboard.
      - **Posture Scorecard (Proposed)**: compare Current (assessed), Planned (projected from accepted remediation), and Target (approved desired state); drill down to the requirement, evidence, finding, or remediation behind each result.
    - **SOMS observations**
      - **Sample observations**: view observed resource access and source, including no observation. No live monitoring runs here.
    - **Full workspace map**
      - **Working page shortcuts** and **mapped-only concept cards**. Service Lifecycle, Work & Handoffs, Knowledge & Policy, and QBR are not full working pages here. Administration and My Plans are available through their own sidebar entries.
  - **Administration & Support**
    - **Administration**: workspace setup summary and shortcuts; no directory or access-grant editing.
    - **Audit Log (Draft, not live)**
      - **Change history**: search by actor, dates, record, or changed field. Defined access changes show before and after.
      - **Access as of a date**: see recorded ITOMS-defined access, not actual system permissions or historical group membership. Missing history is not “no access.”
      - **Audit visibility**: staff see their own records. A manually designated auditor can see other staff’s history only inside an already authorized scope. No live grants have been made.
    - **Users & Access**: read-only sign-in/access information and sample policy audiences.
    - **Company IT Terms Glossary (Draft, not live)**: search the selected company's ratified IT definitions. Assigned stewards can draft and ratify versions. Separate from the ITOMS product glossary. The glossary draws most of its inspiration from industry standards such as ITIL.
    - **Glossary**: search governance and application terms.
    - **Help Center**: workflow guidance and how to report a pilot issue.
      - **Resources (Draft, not live)**: [Ecosystem Vision and Help](start-here-vision-and-help.md) indexes the executive summary for Overview and the expanded staff and manager guide for the shared help map. Both use the [shared definitions](start-here-shareddefinitions.md).
    - **My Profile**: signed-in name, account, sign-in provider, access label, and selected workspace.
    - **Preferences**: start page, compact layout, time zone, date format, and clock display. Saved in the browser only.
    - **About ITOMS**: pilot purpose, limits, and where WAYWO and SOMS fit.

[Draft PR #2](https://github.com/jeretrax/itoms/pull/2) · [Live navigation source](https://github.com/jeretrax/itoms/blob/7fe3745cfd4f2815e6b6efe6fdce362f29491911/web/index.html)

The proposed oversight entries are based on [Work Architecture](work-architecture.md), [Workflow Model](07-ITOMS_WORKFLOW_MODEL.md), [GRC Architecture](grc-architecture.md), and [ADR-0011: Product responsibility boundaries](../../adr/ADR-0011-product-responsibility-boundaries.md). Initiative and Project are existing design concepts; their canonical record boundaries and automated handoff are not yet finalized.

## Module definitions and role-based screens

The sitemap shows what functions exist, not what everyone can see. See the [Master Glossary](../../itoms_glossary.html#context-work-terms) and [Context Architecture](context-architecture.md#applying-context-to-workspace-screens). These roles and screen examples are design guidance, not existing pilot access grants or promises that a screen is live.

| Workspace / capability | What it owns | What the work role brings forward |
| --- | --- | --- |
| Overview & Reports | Orient people to the next decision and summarize authorized status. | Standard User: own work/status. Managers: decisions due, scope and rollups. The underlying records remain in their workspaces. |
| Inventory & Services / Service Commitments (Proposed) | Show assets, services, owners, custodians, and what has been promised. | Asset or service owner: responsibility, scope and exceptions. Management: coverage and commitments. No ticket queue or monitoring console. |
| Resource Access Manager | Document intended access to resources, including the approval and change history. | Resource owner: who should have access and approvals assigned to them. Standard User: authorized resource/assignment view. Existing external permissions are not changed. |
| Catalog / Company Adoptions | Catalog is reusable reference material; Company Adoptions is the selected company's actual policies, standalone commitments, and framework plans. | Program owner: choose and scope a plan. Standard User: see or acknowledge policies assigned to them when supported. Catalog availability does not imply adoption. |
| GRC & Evidence / Compliance Plans / Government Contractor | Govern requirements, controls, evidence, assessments, and remediation decisions. | Contributor: evidence requests in scope. Compliance Lead: reviews, results, and exceptions. Executive: readiness and exposure summaries, not raw evidence by default. |
| Risk Register | Record the risk, accountable owner, proposed treatment, decision, and next review. | Risk owner: maintain and review their records. Authorized approver: accept, mitigate, transfer, defer, or otherwise decide. Ownership alone does not confer approval authority. |
| Initiatives & Projects (Proposed) | ITOMS owns sponsorship, approval, initial delivery lead/team and oversight. WAYWO owns the delivery project and day-to-day execution. | Sponsor: scope and decision. Delivery lead: authorized WAYWO handoff and execution link. Do not duplicate staffing, tasks or time in ITOMS. |
| Budget Management (Proposed) | IT investment budgets, proposed commitments, approvals, and variance review. Accounting remains authoritative for posted actuals. | Budget owner: draft requests and forecast. Assigned approver: decide and review variances. Financial details remain permission-gated. |
| SOMS observations | Show authorized observations and evidence summaries supplied by SOMS; absent observations remain unknown. | IT or compliance reviewer: look at technical findings and source references. Running monitors and telemetry stays in SOMS. |
| Administration & Support / Audit Log (Draft) | ITOMS workspace setup, account context, help, and attributable change history. | Standard User: own history in the draft. Manually designated auditors: broader read-only audit history within their authorized scopes; Company Admin and Compliance Lead are intended candidates, not live grants. Audit permission does not authorize editing history or approving access. |
