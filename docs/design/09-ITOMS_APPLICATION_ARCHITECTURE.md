# ITOMS Application Architecture

**Status:** Active product boundary under [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md); specific deployment design remains proposed.

ITOMS is the multi-tenant management and governance product. It uses shared canonical concepts; it does not need a PSA or monitoring runtime to operate.

## ITOMS services

- Company, site, identity, asset and service relationship context, policy and authorization.
- Executive and manager dashboards, service commitments and management-level delivery status.
- Resource Access Manager: intended access assignments, approvals, reviews and comparison with attributed observations.
- Policy plans and adoption, policy acknowledgements, versioned framework compliance plans and custom compliance items.
- Manual evidence bundles and audit response preparation, control mappings, attributable assessment, risk, findings and remediation decisions.
- Governed policy-approval, acknowledgement, evidence-review and assessment workflows; scoped handoffs and external record references.
- Tenant authorization, provenance, audit history, restricted evidence handling and integration contracts.

## External execution

WAYWO is the product for tickets, dispatch, technician sessions, time, project tasks and operational changes. SOMS is the product for collection, scheduling, control checks, telemetry, alerts and technical verification. ITOMS may surface authorized summaries and links. It does not implement collectors, agent ingress/jobs/rollouts, a support app, or PSA workflow engines; see [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md). Existing specialized systems can remain the source until integrations are ready.

## Deployment shapes

Hosted, co-managed, enclave or self-hosted implementations must preserve canonical identities, scope, tenant isolation and audit behavior. [GRC architecture](grc-architecture.md) supports manual operation independently of monitoring and AI.
