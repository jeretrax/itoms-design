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
    - **Glossary**: search governance and application terms.
    - **Help Center**: workflow guidance and how to report a pilot issue.
    - **My Profile**: signed-in name, account, sign-in provider, access label, and selected workspace.
    - **Preferences**: start page, compact layout, time zone, date format, and clock display. Saved in the browser only.
    - **About ITOMS**: pilot purpose, limits, and where WAYWO and SOMS fit.

[Draft PR #2](https://github.com/jeretrax/itoms/pull/2) · [Live navigation source](https://github.com/jeretrax/itoms/blob/7fe3745cfd4f2815e6b6efe6fdce362f29491911/web/index.html)
