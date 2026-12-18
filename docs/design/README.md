# ITOMS Master Design Index

> **Effective 2026-12-17 — [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md):** Apply this product boundary before the reading order. The Work, Local Agent and Control Monitoring specs retain reusable concepts and interface context, not an ITOMS runtime mandate. Use the abbreviated service/GRC dashboards for active ITOMS experience design. The massive ITSM landscape is catalog reference only.

**Status:** Active

**Purpose:** Define the reading order and stable structure of the ITOMS master design.

Read `REPO_START_HERE.md` before this directory. Root registries and canonical rules remain authoritative where noted by individual documents.

## Foundational set

1. [`01-ITOMS_VISION.md`](01-ITOMS_VISION.md) — enduring product direction and boundary.
2. [`02-ITOMS_DESIGN_PRINCIPLES.md`](02-ITOMS_DESIGN_PRINCIPLES.md) — non-negotiable design principles.
3. [`design-to-implementation-governance.md`](design-to-implementation-governance.md) — canonical design authority, bounded Engineering Work Packages, bidirectional traceability, and design-gap escalation.
4. [`context-architecture.md`](context-architecture.md) — Canonical Data, Organization Profile, Operating Model, Lens, Capabilities, Permissions, Effective Context, and Canonical Persistence.
5. [`work-architecture.md`](work-architecture.md) — Work Functions, flexible Workflows, Work Sessions, guidance, handoffs, exceptions, outcomes, and selective automation.
6. [`asset-architecture.md`](asset-architecture.md) — explicit ownership, temporal custody and deployment, provider service hardware, external-system placement, and inventory scope.
7. [`system-settings-architecture.md`](system-settings-architecture.md) — installation control plane, configuration realms, Information Guard, Channels, AI Sentinel, and restrictive enforcement defaults.
8. [`local-agent-platform-architecture.md`](local-agent-platform-architecture.md) — historical cross-product reference; not ITOMS delivery scope.
9. [`control-monitoring-architecture.md`](control-monitoring-architecture.md) — SOMS runtime and shared evidence interface reference; not an ITOMS runtime.
10. [`grc-architecture.md`](grc-architecture.md) — unified Framework-to-Remediation traceability, manual assessment, Evidence, and Current/Planned/Target posture.
11. [`compliance-driver-analyzer.md`](compliance-driver-analyzer.md) — private-enclave driver discovery, plain-language requirement interpretation, questionnaire workflows, service coverage mapping, and customer/prospect communication.
12. [`03-ITOMS_GLOSSARY_MODEL.md`](03-ITOMS_GLOSSARY_MODEL.md) — terminology governance.
13. [`04-ITOMS_DOMAIN_MODEL.md`](04-ITOMS_DOMAIN_MODEL.md) — canonical ownership boundaries.
14. [`05-ITOMS_OBJECT_MODEL.md`](05-ITOMS_OBJECT_MODEL.md) — first-class concept rules.
15. [`06-ITOMS_RELATIONSHIP_MODEL.md`](06-ITOMS_RELATIONSHIP_MODEL.md) — graph and historical relationship rules.
16. [`07-ITOMS_WORKFLOW_MODEL.md`](07-ITOMS_WORKFLOW_MODEL.md) — versioned work progression.
17. [`08-ITOMS_INFORMATION_AND_DATA_MODEL.md`](08-ITOMS_INFORMATION_AND_DATA_MODEL.md) — information layers, provenance, and history.
18. [`09-ITOMS_APPLICATION_ARCHITECTURE.md`](09-ITOMS_APPLICATION_ARCHITECTURE.md) — logical services and deployment shapes.
19. [`10-ITOMS_EXPERIENCE_AND_UI_MODEL.md`](10-ITOMS_EXPERIENCE_AND_UI_MODEL.md) — role-centered interaction model.
20. [`11-ITOMS_INTEGRATION_SECURITY_AND_GOVERNANCE.md`](11-ITOMS_INTEGRATION_SECURITY_AND_GOVERNANCE.md) — connectors, security, and governance.
21. [`12-ITOMS_DESIGN_REGISTER.md`](12-ITOMS_DESIGN_REGISTER.md) — durable design inbox and decision history.

## Detailed specifications

- [`company-department-scope-and-policy-assignment.md`](company-department-scope-and-policy-assignment.md) — company and department boundaries, explicit parent policy assignment, cross-product selectors, and pilot acceptance checks.

- [`canonical-ontology-v1.md`](canonical-ontology-v1.md) — proposed shared IT Visualized / Atlas vocabulary reconciled to existing ITOMS IDs, with definition/instance boundaries and canonical extensions under ADR-0010.
- [`atlas-itoms-schema-contract-v1.md`](atlas-itoms-schema-contract-v1.md) — proposed versioned references, snapshots, derivatives, private Compliance Driver Analyzer handoff, promotion gates and conformance checks. Executable transport contracts live in [`contracts/`](../../contracts/README.md); entity definitions remain in the root registries.

- [`applications/email-domain-security.md`](applications/email-domain-security.md) — historical monitoring vertical slice; execution assigned to SOMS.
- [`mockups/grc-solutions-landscape-summary.html`](mockups/grc-solutions-landscape-summary.html) — accepted target experience and capability-coverage goal for the complete GRC policy, procedure, control, implementation, evidence, assessment, remediation, service, work, and reporting landscape.
- [`templates/engineering-work-package-template.md`](templates/engineering-work-package-template.md) — placeholder-only governed handoff from approved design to implementation.

## Naming and structure

- Existing numbered foundational filenames are stable compatibility names and should not be renamed merely for stylistic consistency.
- New cross-cutting architecture documents use lowercase kebab-case descriptive names, as established by `context-architecture.md`.
- Detailed specifications and governed templates live in purpose-named subdirectories rather than expanding the foundational set without design review.
- Material architectural changes require a design-register entry and, when durable boundaries change, an ADR in `/adr`.
- References should use repository-relative Markdown links and preserve filename case.

## Conceptual dependency

The Vision and Design Principles establish intent. Design-to-Implementation Governance preserves canonical authority and traceability as approved design becomes bounded engineering work and implementation discoveries return for design reconciliation. Context Architecture determines the Effective Context in which a person operates. Work Architecture determines the Work Function being performed, its possible progression, and continuity through a Work Session. Asset Architecture applies canonical identity, temporal relationships, and work orchestration to ownership, custody, deployment, and service hardware. System Settings Architecture supplies configuration and enforcement policy across the installation without replacing canonical truth or the other architectures. Local Agent Platform Architecture applies those boundaries to the trusted endpoint presence, secure communication, offline operation, local support, and controlled execution. Control Monitoring applies the same foundations to continuous observation and evaluation. GRC Architecture applies them to obligations, reusable Controls, scoped implementation, Evidence, attributable Assessment, Findings, Remediation, and progress from Current to Target Posture. Domain, Object, Relationship, Workflow, and Data models define persistent truth and reusable definitions. Application, Experience, Integration, Security, and Governance documents define how they are delivered and controlled.
