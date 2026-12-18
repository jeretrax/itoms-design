# ITOMS GRC Architecture

**Status:** Proposed

**Purpose:** Define the unified Governance, Risk, and Compliance capability by which ITOMS represents obligations, reusable safeguards, scoped implementation, evidence, assessment, gaps, remediation, and progress from current posture toward target posture.

## Core decision

ITOMS uses one canonical GRC graph rather than separate compliance checklists for each framework:

`Framework → Requirement ↔ Control → Control Implementation → Evidence → Assessment → Finding → Remediation`

The chain expresses traceability, not a rigid Workflow. Controls and Requirements have a many-to-many relationship. Evidence may support several implementations, assessments, or Findings. An Assessment may evaluate a Requirement, Control, Control Implementation, or defined scope. A Finding may identify a gap without forcing immediate remediation, and a Remediation may coordinate one or more Tasks or Projects.

Version 1 is manual and progress-focused. It provides structured assessment, evidence attachment, gap identification, proposed remediation, planning, and traceable progress. Automated evidence collection and continuous evaluation may be added later through Control Monitoring, but automation does not replace attributable assessment or canonical state.

## Target product goal

The [GRC Solutions Landscape Summary](mockups/grc-solutions-landscape-summary.html) is the accepted target experience and capability-coverage goal for GRC in ITOMS.

The goal is not merely to reproduce the mockup as one enormous screen. The goal is for ITOMS to make the complete security, risk, governance, compliance, resilience, policy, procedure, control, service, evidence, assessment, remediation, and improvement landscape available through one coherent GRC capability.

The resulting capability must allow an authorized person to understand, in one connected environment:

- what the organization could adopt, configure, subscribe to, document, assess, or improve;
- what is applicable to the organization and why;
- what has been selected, adopted, purchased, assigned, or declined;
- what is currently implemented and operating;
- what is supported by Evidence and what remains unverified;
- what the latest approved Assessment concluded;
- what gaps and Findings remain;
- what Remediations have been proposed, accepted, deferred, rejected, completed, or verified;
- what effort, cost, dependencies, services, Tasks, or Projects are associated with improvement;
- how Current Posture compares with Planned and Target Posture;
- which Framework Requirements and reusable Controls are affected by each decision.

The landscape should be consumable by an ordinary business manager while retaining drill-down for technicians, assessors, auditors, security personnel, service managers, and executives. It should make both existing work and additional available solutions visible without presenting optional services as already included, planned work as verified, or broad visibility as authorization to restricted records.

### Goal versus literal interface

The mockup establishes required breadth, connectedness, visibility, posture comparison, filtering, traceability, and navigation intent. Its exact dimensions, generated sample entries, record counts, percentages, colors, wording, and card layout are illustrative. They are not canonical data, a mandatory final screen layout, or a claim that every solution applies to every organization.

The final interface may provide summary, filtered, role-specific, Work-oriented, Data-oriented, mobile, executive, customer, and detailed views. Those views must all resolve to the same canonical GRC graph and must collectively preserve the whole-landscape goal.

### Capability rather than silo

“GRC module” may be used conversationally for the user-facing capability area. Architecturally, GRC remains a cross-cutting ITOMS Capability and Workspace, not a module-owned data silo. It uses canonical Companies, People, Assets, Applications, Policies, Frameworks, Requirements, Controls, Control Implementations, Evidence, Assessments, Findings, Remediations, Risks, Work Sessions, Tasks, Projects, costs, subscriptions, and relationships.

GRC processes are responsible for progressively turning the possible landscape into attributable organizational decisions, implementation records, Evidence, Assessment Results, Findings, accepted plans, completed work, and verified improvement.

## Standards alignment

The terminology and separation align conceptually with the [NIST Open Security Controls Assessment Language layers and models](https://pages.nist.gov/OSCAL/learn/concepts/layer/): control catalogs, profiles and mappings; system and component implementation; assessment plans and results; Findings with supporting Evidence; and Plan of Action and Milestones remediation. ITOMS uses broader cross-framework business terms and does not claim OSCAL serialization or conformance in V1. Future import or export must map explicitly and preserve canonical IDs, source versions, and provenance.

## Canonical concepts

### Framework

A **Framework** (`OBJ-FWK-0001`) is a named, versioned body of governance, risk, compliance, security, privacy, contractual, or operational guidance issued or maintained by an identifiable authority. Examples may include CMMC, NIST CSF, CIS Controls, or a customer-defined framework.

A Framework provides structure and provenance. It does not create duplicate Controls for every framework version.

### Requirement

A **Requirement** (`OBJ-REQ-0001`) is a versioned statement within a Framework that expresses an obligation, expected outcome, practice, criterion, or condition that can be evaluated.

Requirement identity preserves the source framework, source identifier, version, text, applicability, and effective period. A Requirement is not the same as a Control: it states what must be achieved, while a Control describes a reusable safeguard or practice used to meet one or more Requirements.

### Scoped Requirement

A **Scoped Requirement** is a company compliance plan's application of an existing, versioned Requirement to a defined company scope. It is a tracked relationship, not a copy of the catalog Requirement or a new first-class object. Record the plan, Requirement identifier and version, applicability and rationale, accountable owner, effective dates, and the applicable systems, sites, people, or data. Where relevant, capture assessment objectives, trigger, cadence, due date, and acceptable Evidence. Changes to company scope do not change the source Requirement.

The company may link an existing Policy, Procedure, or Control Implementation, or document a gap. Linking says how the company intends to address the Requirement; it does not assert satisfaction. One implementation can exist before any compliance plan. When a plan is added, **reevaluate** that existing implementation against the plan's scope, period and criteria; do not duplicate its record or Evidence.

If ongoing proof is required, track each reporting period or event as a dated occurrence against the Scoped Requirement. That occurrence may link to an optional WAYWO ticket; neither a ticket nor a formal sign-off is required to log a suitable dated report when the requirement only asks for documentation. A single occurrence may be referenced by multiple scoped requirements when the work and scope match.

### Control

A **Control** (`OBJ-CTL-0001`) is a reusable, measurable safeguard or practice. Controls relate many-to-many with Requirements so the same implementation and Evidence can support several frameworks without duplication.

The mapping must retain mapping type, rationale, provenance, effective version, and coverage characterization when material. A mapping does not by itself prove that the Requirement is satisfied.

### Control Implementation

A **Control Implementation** (`OBJ-CIM-0001`) describes how a Control is implemented, planned, inherited, shared, or intentionally not implemented for a defined organization, system, service, Asset, Location, engagement, or other scope.

It provides the implementation narrative, scope, responsible party, operating frequency, implementation status, applicable dates, and relationships to Evidence and work. The Control remains the reusable definition; the Control Implementation is the contextual realization.

### Service Linkage

A **Service Linkage** connects a scoped Control Implementation to the Service Capability that delivers, operates, supports, or otherwise contributes to that implementation for a customer or defined scope.

The relationship extends the GRC graph without changing assessment truth:

`Requirement ↔ Control → Control Implementation → Service Capability → Customer Service Entitlement → Service Package`

Service Capability represents the stable operational capability. Customer Service Entitlement represents whether and how that customer is entitled to receive it. Service Package represents the commercial grouping through which the entitlement may currently be provided.

Service Linkage is many-to-many and effective-dated. A Control Implementation may depend on several capabilities, and one capability may support several Control Implementations or requirements. The relationship must preserve scope, provider/responsible party, relationship type, effective period, status, provenance, and history.

Service Linkage is explanatory and operational, not assessment Evidence by itself. A customer may be entitled to a capability that is not implemented correctly, and a Control may be implemented outside an MSP service. Current Posture changes only through the governed Evidence and Assessment model.

This linkage must support reverse traceability so ITOMS can explain both why a service capability is being provided and which requirements, outcomes, Controls, and customer implementations depend on it. Package changes must not rewrite historical service coverage or prior analysis.

### Evidence

**Evidence** (`OBJ-EVD-0001`) is the governed artifact, assertion, record, measurement, document, screenshot, configuration result, approval, interview result, or other support used to substantiate an implementation, assessment result, Finding, remediation, exception, or decision.

Evidence is referenced rather than copied for each framework. Evidence attachment must support metadata including:

- evidence type, title, description, and source;
- owner, custodian, submitter, and verifier where applicable;
- collection or creation time and relevant coverage period;
- related canonical objects, scope, Requirements, Controls, implementations, Assessments, and Findings;
- provenance, verification state, integrity reference, and source-system identifier;
- classification, handling, retention, expiration, review date, and access restrictions;
- version, supersession, and historical validity.

An attachment proves only what its scope, period, provenance, and assessment support. Presence of a file does not automatically satisfy a Control.

### Assessment

An **Assessment** (`OBJ-ASM-0001`) is an attributable, scoped evaluation against a defined Framework, Requirement set, Control set, implementation set, or target baseline at a point in time or over a stated period.

V1 Assessments are manual. A qualified actor reviews the applicable Requirement, Control, Control Implementation, and Evidence and records an assessment result with rationale. Imported or automated observations may be presented later as inputs, but they remain distinguishable from the assessor's conclusion.

An **Assessment Result** is the versioned relationship/result record that connects an Assessment to its evaluated subject and records state, rationale, assessor, time, Evidence, exceptions, and review status. It is not promoted as a separate first-class object in this decision.

For a compliance plan, the **Assessment Result** references the Scoped Requirement, evaluated period or occurrence where applicable, applicable criteria or assessment objectives, and the specific implementation and Evidence versions considered. Capture assessor identity and basis (self-attestation, internal review, or independent assessment as applicable). Keep implementation status, Evidence receipt or review, and the assessment conclusion separate. If the requirement is only to document quarterly backup activity, a suitable dated report covering the required systems and quarter can support the result without another ticket or sign-off. It does not establish a successful restore. A new framework or assessment period receives its own result; previous conclusions, Evidence, and implementation history remain intact.

### Finding

A **Finding** (`OBJ-FND-0001`) is the existing cross-domain, evidence-backed conclusion that an expected condition, Control, or Requirement is not met or requires disposition. GRC reuses Finding rather than creating a separate compliance-gap object.

A posture gap may create or relate to a Finding when an attributable conclusion and lifecycle are needed. A calculated difference between current and target posture is not automatically a Finding.

### Remediation

A **Remediation** (`OBJ-REM-0001`) is a proposed or accepted plan for correcting, mitigating, compensating for, or otherwise addressing one or more Findings or posture gaps.

A Remediation records scope, intended outcome, proposed approach, responsible party, dependencies, estimated effort, estimated cost, timing, priority, acceptance decision, target effect, and relationships to Tasks, Projects, Evidence, and verification. It is not itself a Task or Project. Work Architecture coordinates execution.

## Assessment states

The canonical V1 assessment states are:

| State | Meaning |
| --- | --- |
| **Satisfied** | Available Evidence and assessor rationale support that the evaluated expectation is met for the stated scope and period. |
| **Partial** | The expectation is met only in part, only for part of the scope, or with material limitations that prevent a Satisfied conclusion. |
| **Unsatisfied** | Available Evidence and assessor rationale support that the expectation is not met for the stated scope and period. |
| **Not Assessed** | No approved conclusion exists for the stated scope and assessment baseline. This is not equivalent to Satisfied or Unsatisfied. |

These are assessment conclusions, not Workflow statuses, implementation lifecycle states, risk decisions, or remediation states. A state change creates assessment history; it does not rewrite the prior conclusion.

## Current, planned, and target posture

### Current Posture

**Current Posture** is the latest approved, attributable assessment state for the applicable scope and baseline. It represents assessed truth, including its assessment date, Evidence coverage, exceptions, and confidence or review status where applicable.

Completing a Task, uploading Evidence, editing an implementation narrative, or accepting a Remediation does not by itself change Current Posture. Current Posture changes when an authorized Assessment concludes and records a new supported state.

### Planned Posture

**Planned Posture** is a projection of the posture expected if accepted Remediations achieve their explicitly stated target effects. Accepting a proposed Remediation includes it in Planned Posture. Rejecting, deferring, or merely drafting it does not.

Planned Posture is not verified compliance and must always be labeled as projected. It retains the Remediation assumptions, effort, cost, dependencies, target date, and affected Requirements, Controls, and implementations.

### Target Posture

**Target Posture** is the approved desired state for a defined organization, system, service, Framework, Control Domain, or other scope and target date. It expresses the baseline the organization intends or is obligated to reach.

Target selection does not alter Current Posture. A target can be changed prospectively with approval and history, but it must not be used to rewrite prior obligations or assessment results.

### Percentages and score interpretation

Scorecards show Current, Planned, and Target percentages with the underlying counts and status distribution. Each percentage must identify its scope, baseline or Framework version, as-of or target date, calculation policy, exclusions, treatment of Not Assessed items, and treatment of Partial items.

The final weighting formula, cross-framework aggregation policy, and treatment of alternative or compensating Controls remain open design decisions. V1 must not present a percentage as an external certification or compliance determination unless the applicable methodology and authority support that claim.

## Company Adoptions and Catalog

### Company Adoptions tree

Start the GRC workspace with the selected company and show its actual and planned adoptions, not the full reference catalog. Keep the first level simple:

~~~text
Company Adoptions
  Framework plans
    CMMC Level 1 readiness
      Scoped requirements
  Individual adoptions
    Company policies
    Standalone requirements and control implementations
~~~

A framework plan expands to the source Framework version and its Requirement checklist. Show what is applicable, still needs scoping, or is not applicable; never hide a source requirement just because a suggested policy was not adopted. A scoped row opens the linked Policies, Procedures, Control Implementations, Evidence, and Assessment Results. Individual adoptions are not one-item plans; they reference the same company records if later linked to a framework. Retain company and site context across navigation. Records with multiple links remain single records.

### Catalog definition and browsing

**Ratified 2026-12-18 (America/Chicago).** The **Catalog** is one searchable reference library for what a company *could* adopt or implement. It is not a list of what the company already uses. **Company Adoptions** is the separate company-scoped view of what it has chosen and how that choice is progressing. See [DR-013](12-ITOMS_DESIGN_REGISTER.md#dr-013--one-grc-catalog-with-type-views).

- Show four type views: **Frameworks**, **Requirements**, **Policies**, and **Controls**. Default to **Frameworks** when opening the catalog to start a plan.
- Search across all four types by default, with type badges on results. A user can narrow search to one type or explicitly browse **All types**. Do not open the unfiltered everything list by default.
- Opening a Framework shows its complete Requirement checklist together, with source identifiers and versions. Requirements link to recommended Policies and mapped Controls; browsing a mapping does not establish satisfaction.
- Individual Policies, Requirements, or Controls may start a company adoption without a one-item framework plan. A selected Control becomes operational only as a scoped Control Implementation; selection alone does not change implementation or assessment status.
- Procedures, proof examples, and related questions are detail links, not additional top-level types. Tenant Evidence and assessment history are never catalog results. Company Adoptions resolves to the selected company and to the caller's authorized scope.

### Terms at a glance

| Term | What the record means |
| --- | --- |
| **Framework** (`OBJ-FWK-0001`) | A versioned reference that groups one or more Requirements and can also supply applicability or assessment guidance. |
| **Requirement** (`OBJ-REQ-0001`) | What a source asks to be achieved or demonstrated. Preserve its source, identifier, and version; the company cannot change it by editing a Policy. |
| **Policy** (`OBJ-POL-0001`) | The company's adopted rule or statement of expected behavior, responsibilities, or configuration. A catalog template is not a company policy until adopted. The policy can match or exceed an external requirement; approval does not prove operation. |
| **Control** (`OBJ-CTL-0001`) | A measurable safeguard or practice that can address one or more Requirements. It is a definition, not a deployed setting. |
| **Control Implementation** (`OBJ-CIM-0001`) | How a company realizes a Control: covered systems or people, scope, owner, settings, and applicable trigger, cadence, or always-on operation. Record one implementation per actual deployment; retain revisions when that deployment changes. |
| **Evidence** (`OBJ-EVD-0001`) | An attributable artifact or assertion that supports a claim for a stated scope and period. An upload, attestation, and independent verification are not interchangeable. Record type, source, submitted time, coverage time or period, and review status separately. |
| **Scoped Requirement** | A company plan's application of a versioned Requirement, with applicability, scope, owner, and when applicable a cadence or due date. This is a relationship record, not a new catalog term or Object ID. |
| **Assessment Result** | The attributable conclusion for the applicable scope, assessed period, and criteria, referencing specific Evidence and implementation versions. This is a result record under Assessment (`OBJ-ASM-0001`), not a new Object ID. |

**Example:** An administrator finds an MFA sample Policy and a privileged-access Control. The company adopts the Policy and records its actual Microsoft 365 MFA implementation with the relevant scope. A later plan reevaluates the same implementation and dated Evidence against its own Requirements; it records its own Assessment Result without copying the implementation or importing a prior verdict. Where a recurring Requirement only asks for a dated record, appropriate Evidence may be enough without a separate WAYWO ticket or sign-off.

## Scorecard and drill-down requirements

The GRC Scorecard presents two coordinated views of the same canonical graph:

- **Control Domain view:** posture grouped by a governed control category such as Identity and Access, Asset Management, Data Protection, or Incident Response.
- **Framework view:** posture grouped by Framework and Requirement hierarchy.

“Control Domain” in this context is a classification or reporting taxonomy. It must not be confused with an ITOMS Primary Domain or `PrimaryDomainID`. Its final canonical taxonomy and promotion boundary remain under review.

For each supported row or group, the Scorecard shows Current, Planned, and Target posture side by side, including state counts and progress toward the target. A user with the appropriate Permissions can drill through:

`Scorecard → Framework / Control Domain → Requirement → mapped Control → Control Implementation → Service Linkage / Evidence / Assessment Result → Finding → Remediation → Task or Project`

The interface must explain why a value exists and must preserve scope while moving between framework and control-oriented views. It must not duplicate the underlying records to produce each view.

## Gaps and remediation planning

A **gap** is the explainable difference between Current Posture and Target Posture for a defined scope. It is derived from approved target and assessment records and is not independently promoted as a canonical object in V1.

A gap may produce one or more proposed Remediations. A proposed Remediation includes:

- affected Requirement, Control, Control Implementation, Finding, and scope;
- intended target effect and expected posture change;
- effort estimate and estimating basis;
- cost estimate, currency, range or confidence, and estimating basis;
- dependencies, assumptions, constraints, priority, and target timing;
- proposed responsible party and approval requirements;
- related Task, Project, Workflow, or external work when accepted.

Acceptance is an attributable planning decision. It updates Planned Posture, not Current Posture. Completion must be followed by Evidence and reassessment before the verified posture changes.

## Manual V1 Work Function

The initial Work Function is:

`Select Scope and Target → Map Applicable Requirements and Controls → Document Control Implementations → Attach or Reference Evidence → Perform Manual Assessment → Record Findings → Propose Remediations → Estimate Effort and Cost → Accept / Defer / Reject → Coordinate Tasks or Projects → Verify Evidence → Reassess → Report Progress`

This is guided work, not a rigid sequence. Users may assess incrementally, revisit conclusions, attach Evidence later, split remediation work, record exceptions, or defer a decision. Work Sessions preserve context across Frameworks, Requirements, Controls, Evidence, Findings, Remediations, Tasks, and Projects.

## Relationship to Control Monitoring

GRC defines obligations, reusable Controls, scoped implementations, manual assessment, target posture, Findings, and remediation governance. [Control Monitoring](control-monitoring-architecture.md) observes and evaluates operational conditions.

Future automation may suggest Evidence, prepopulate assessment inputs, or continuously evaluate a Control. It must preserve source provenance and cannot silently convert an Observation into an approved Assessment Result. Operations and GRC reference the same canonical Evidence rather than copying it.

## Context, permissions, and history

Effective Context determines which organizations, scopes, Frameworks, implementations, Evidence, Findings, costs, and work a person may discover or act upon. Lens and scorecard presentation never grant access.

The architecture must preserve:

- Framework and Requirement versions;
- effective-dated mappings and applicability decisions;
- Control Implementation history and responsible parties;
- effective-dated Service Linkage, Service Capability, customer entitlement, package membership, and responsible provider history;
- Assessment scope, baseline, result, rationale, assessor, and approval;
- Evidence version, period, provenance, classification, and retention;
- Finding and Remediation decisions, estimates, approvals, and state changes;
- the calculation policy behind every historical posture value;
- Current, Planned, and Target posture as distinct historical views.

## V1 boundary

V1 includes manual Framework and Requirement setup or import, many-to-many Control mapping, scoped Control Implementations, effective-dated Service Linkage to Service Capabilities and customer entitlements, Evidence attachment and metadata, manual Assessments using the four canonical states, Findings, proposed Remediations with effort and cost estimates, acceptance-driven Planned Posture, progress scorecards, and drill-down to work.

V1 does not require automated evidence collection, continuous control monitoring, AI assessment, automatic remediation, certification issuance, or a universal scoring formula. Those capabilities require separately approved design and Engineering Work Packages.

## Validation questions

1. Can every score be traced to versioned Requirements, Controls, implementations, Assessments, and Evidence?
2. Are Requirements and Controls many-to-many without duplicated safeguards?
3. Is the scoped Control Implementation distinct from the reusable Control?
4. Are Current, Planned, and Target Posture visibly different and historically reconstructable?
5. Does accepting a Remediation change only Planned Posture until reassessment verifies the outcome?
6. Are Not Assessed and Unsatisfied kept distinct?
7. Can Evidence be reused without losing scope, provenance, classification, or access control?
8. Can users drill from posture to Requirement, Control, Evidence, Finding, Remediation, and work?
9. Does V1 remain useful when every assessment and evidence decision is manual?
10. Are formula, weighting, applicability, exception, and certification claims explicit rather than implied?
11. Can ITOMS trace a Control Implementation to the capability and customer entitlement that currently delivers it without treating subscription as proof of satisfaction?
12. Can package changes occur without rewriting historical Service Linkage or prior assessment truth?
