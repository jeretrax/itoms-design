# ITOMS Experience and UI Model

> **Effective 2026-12-17 — [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md):** The ITOMS front door is executive and manager oversight, services, resource access intent, policy adoption, compliance, evidence and audit response. Operational queues, dispatch, technician and telemetry views below are not ITOMS delivery requirements. Use authorized summaries and handoffs to WAYWO/SOMS; use the abridged posture dashboard as the ordinary management view.

**Status:** Proposed

ITOMS navigation is centered on the user's role, current position, responsibilities, and next meaningful action. Object-centric lists remain available without becoming the whole application.

## Experience structure

- A persistent application shell supports tenant and workspace context.
- A Workspace presents the current governance or management function. Technician Work Sessions are linked from WAYWO.
- Each workspace or capability area may provide contextual sub-navigation without becoming a separate data silo.
- Journey or workflow banners show current stage, blockers, ownership, and next steps.
- Navigation may follow work across objects, organizations, documents, and applications while preserving previous, current, and next work items.
- Role-specific Facets present the same canonical truth differently for end users, IT staff, department managers, executives, and MSP personnel.
- Dense operational tables provide saved views, filters, sorting, grouping, and a Datto RMM-style field chooser.

## Standard views

- guided workspace
- list and inventory
- detail and relationship view
- timeline and history
- task or required step
- report and assessment
- training and knowledge
- evidence and verification

Customer-facing views explain what is happening, why it matters, what is needed from the customer, and what happens next while keeping credentials and technician-only details hidden.

ITOMS shows scoped summaries from SOMS with source, evidence, expectation, accountable party, and latest verification, subject to authorization. Technical investigation and collection health views remain in SOMS.

Administrative views expose ITOMS settings and assessment context, not technician dispatch or telemetry administration.

The GRC Scorecard presents Control Domain and Framework views over the same records, with Current, Planned, and Target percentages side by side. It also shows underlying state counts and makes the calculation scope, date, and policy discoverable. Drill-down preserves context from scorecard to Requirement, Control, Control Implementation, Evidence, Assessment Result, Finding, Remediation, and related Task or Project. Planned values must be visually and semantically distinguishable from assessed Current Posture.

The [GRC Solutions Landscape Summary mockup](mockups/grc-solutions-landscape-summary.html) is the accepted target experience and capability-coverage goal for GRC. Future interfaces may divide or adapt the presentation by role, scope, device, Work Function, or Workspace, but they must collectively preserve its full-landscape visibility, Current/Planned/Target comparison, adoption and service choices, cross-framework traceability, and drill-down to evidence and work. The oversized canvas and generated entries remain illustrative rather than a mandatory final layout or normative control catalog.

Detailed visual behavior remains an Interface Architecture concern. Work requirements and terminology are defined in [`work-architecture.md`](work-architecture.md), monitoring experience requirements in [`control-monitoring-architecture.md`](control-monitoring-architecture.md), and GRC scorecard requirements in [`grc-architecture.md`](grc-architecture.md).
