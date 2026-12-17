# ADR-0011 — Product Responsibility Boundaries: ITOMS, WAYWO, and SOMS

**Status:** Accepted  
**Effective:** 2026-12-17  
**Authority:** Product-owner decision; applies to new ITOMS designs and Engineering Work Packages.

## Decision

ITOMS is the management and governance product for executives, managers, and GRC teams. It owns what is expected, adopted, assigned, and assessed. It is not the PSA, technician console, or monitoring runtime. Effective on this date, product ownership of the capabilities below is reassigned; this records a design change, not a claim that runtime services were moved or deployed.

| Product | Owns |
| --- | --- |
| ITOMS | Company/site context; asset and service responsibility; commitments and service delivery summaries; Resource Access Manager's intended access, approvals, and review; policy plans, policy adoption and acknowledgements; framework-specific compliance plans, audit intake and response preparation, manual evidence and assessor conclusions; business findings, risk acceptance, remediation decisions and executive reporting. |
| WAYWO | Service desk/PSA work: intake and queues, triage, dispatch, ticket ownership, technician work and support sessions, time entry, project/task execution, and operational change tracking. Provider systems may remain authoritative until replaced. |
| SOMS | Collection, scheduling, monitoring health, raw observations, control checks, DNS/email/network and endpoint monitoring, alerting and technical verification. Provides scoped evidence or references to ITOMS and can hand operational follow-up to WAYWO. |

ITOMS may show authorized summaries or link to external records. A management approval and scoped obligation belong in ITOMS; a technician assignment and execution record belong in WAYWO; observations and technical test results belong in SOMS. Manual ITOMS operation remains supported without either integration. Source identifiers, scope, provenance and tenant authorization travel through the boundary; links do not extend authorization.

## Hard limits for ITOMS delivery

- Do not build an ITOMS help desk, dispatch queue, ticket workflow, time tracker, technician support console, or project/change execution engine.
- Do not build ITOMS monitoring workers, probes, telemetry pipelines and alert queues, or a device-agent runtime, remote job dispatcher, agent update/rollback service, or endpoint support app. SOMS owns monitoring-side agent inputs when needed; any technician-side execution belongs with WAYWO or existing tooling. A future shared edge platform needs a separate decision and is not an ITOMS dependency.
- Keep management workflows such as approval, acknowledgement, manual evidence upload, assessment, and remediation decisions. Do not infer that a policy is implemented from adoption, a control is satisfied from evidence arrival, or posture improved from ticket closure. Apply [ADR-0008](ADR-0008-unified-grc-posture-and-remediation.md).

## Consequences and supersession

This decision supersedes the product-placement portions of [ADR-0003](ADR-0003-work-architecture-and-work-session.md), [ADR-0007](ADR-0007-control-monitoring-and-email-domain-security.md), and [ADR-0009](ADR-0009-local-agent-platform-and-secure-device-communication.md), not their reusable concepts. Keep canonical IDs, historical decisions, and source contracts. Treat legacy execution specs and the massive ITSM mockup as references, not ITOMS backlog. The accepted GRC landscape remains a capability reference, not a requirement to duplicate operational consoles. No cross-repository implementation or runtime migration is authorized by this design record alone.

**Example:** ITOMS records a backup commitment. SOMS observes and documents a failure. WAYWO holds the corrective work. ITOMS updates assessed posture only after supported reassessment.
