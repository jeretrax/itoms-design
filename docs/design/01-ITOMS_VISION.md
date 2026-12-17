# ITOMS Vision

**Status:** Active product boundary under [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md).  
**Purpose:** Give executives, managers, and GRC teams a clear view of what IT owes the business and what can be proven.

ITOMS is the management and governance product for IT operations. It retains the company, site, asset, resource, service, and responsibility context that makes policy, compliance, evidence and decisions meaningful. It tracks what's expected, adopted, assigned, assessed, and still unresolved across the customer lifecycle; it does not run that lifecycle's technician work.

## Core product scope

- Executive and manager dashboards: service commitments, ownership, current/planned/target posture, and actions requiring a decision.
- Company/site context, assets and service relationships, Resource Access Manager for intended access and approvals.
- Policy plans, policy adoption and acknowledgement, compliance plans and versioned framework checklists, audit response preparation, manual evidence, assessment, and risk decisions.

## Product boundary

**WAYWO** owns the PSA and work execution: tickets, queues, dispatch, time, support sessions and change execution. **SOMS** owns monitoring: collection, signals, alerts and technical verification. ITOMS links to authorized status and evidence and can hand off work without owning those consoles. It must remain useful without either integration.
