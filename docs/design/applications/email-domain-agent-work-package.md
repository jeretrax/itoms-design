# Domain Monitoring: first engineering work package

**Reference:** Domain Monitoring / first slice  
**Status:** Draft for design review. Product owner agreed to begin the scoped design and fixture prototype on 2026-12-12. Live release or canonical schema changes are not approved by this package.  
**Design baseline:** Linked sources below; pin the accepted design commit before live implementation.

## Objective and boundaries

One Domain Monitoring module under Control Monitoring → Security Monitoring → Email & Domain Security, with Domain Monitor as its agent identity. One WAYWO-style web application with Toolbox and Monitored Domains views. ITOMS owns domain, observation, finding and evidence; WAYWO owns work and labor. Labels are provisional. Do not add canonical object types or duplicate registries.

## Canonical design sources

- [Email & Domain Security](email-domain-security.md), [Control Monitoring](../control-monitoring-architecture.md), [GRC](../grc-architecture.md).
- [Effective Context](../context-architecture.md), [Work Architecture](../work-architecture.md), [Asset Architecture](../asset-architecture.md) and [Information Guard, Channels and Connectors](../system-settings-architecture.md).
- [Design Register](../12-ITOMS_DESIGN_REGISTER.md) and [implementation governance](../design-to-implementation-governance.md).

Reuse Internet Domain OBJ-IDN-0001, Company OBJ-CMP-0001, Observation OBJ-OBS-0001, Evidence OBJ-EVD-0001, Finding OBJ-FND-0001, Case OBJ-CAS-0001, Policy OBJ-POL-0001, Control OBJ-CTL-0001 and Assessment OBJ-ASM-0001. Distinguish canonical IDs from tenant-scoped record IDs. An incident is a classified Case.

## Required behavior

1. **Toolbox:** Enter an approved domain, choose a check and Run Now. Show record data, source, observed UTC time, detailed verdict, and a copyable raw result. Initial rule families: MX, SPF, known DKIM selector, DMARC, and observed authoritative/recursive DNS answers (with TTL when supplied). No selector is not proof of absent DKIM; missing answers, timeout and confirmed absence are different. One-off lookups do not create durable evidence until explicitly saved.
2. **Monitored Domains:** Enroll against an existing authorized Internet Domain; set cadence and timezone; pause, resume or Run Now. Display last attempt, last success and next run separately. Manual and scheduled runs share the same collection/evaluation pipeline and versioned profile. Append dated observations for enrolled checks; preserve before/after and alert only when policy warrants it. Report last old / first new observation and never infer an exact edit time from polling. Pause blocks future scheduled enqueue, not explicitly authorized manual runs. Queue replay uses a stable scheduled occurrence key, without duplicate evidence or findings.
3. **Use this result:** Preview the saved observation, manual note, tenant, destination and effect. Save one attributable evidence record with an immutable link. Attach that reference to an existing ITOMS Case, or to a review/assessment with a relevant Control or Policy; optionally draft a Finding for review. Link to an existing WAYWO work item or prepare a draft with an owner and next action. No auto-incident, policy edit, control attestation, customer notification, or labor entry. Verify same-tenant destination and permission independently; replays must not duplicate links.
4. **Recheck:** Use the same domain/check to append new evidence. Link prior evidence rather than rewriting it. Verified result updates the review context but never silently closes a Case or marks a Policy compliant.
5. **Channels:** One application service and tool authorization model. Web and later email/Teams are separate policy boundaries, with separate technical connectors. Internal chat, verified email reply and Teams mention can call explain, history, recheck or schedule recheck subject to authorization and audience. Thread metadata is context, not identity. Only permitted context enters model calls; deterministic evaluators own verdicts.

## Implementation surfaces and dependencies

Reuse the WAYWO interaction and Entra sign-in patterns, not its data/schema or runtime identity. Target ITOMS API, server-authorized Postgres writes and a shared queue worker; use tenant isolation and least-privilege identities. First commit is a synthetic, in-memory browser prototype within the application repo. It does not provision Azure or call DNS, Postgres, Microsoft 365 or WAYWO. Next build slices: verified DNS collector + persisted run history; scheduler and monitor health; approved real evidence/work link APIs; channel adapters. Use configured retention and Information Guard review before ingesting message content or reports. DMARC aggregate reports follow the DNS slice; out of scope now: mailbox reading for evidence, real test messages, active SMTP probes, auto DNS changes, generalized monitoring and live deployment.

## Acceptance criteria and evidence

- Same fixture gives the same verdict in Toolbox and the monitored view. Confirm raw output and last-success behavior; failure is visible and not rendered as unchanged. Test stable run identity and duplicate-link prevention with an isolated fixture.
- A manually saved SPF observation links once to each synthetic destination and survives recheck as historical evidence. Record a cross-tenant rejection expectation for every eventual real handler. No production writes or external calls in the prototype.
- Real implementation must verify database durability, signed-in user identity, tenant and audience isolation, approved retention, scheduler idempotency, and each destination authorization via integration tests before release.

## Open gates, risks and escalation

Resolve exact run retention, policy-driven alert thresholds, canonical evidence and CASE/assessment references, WAYWO API identity/write contract, and tenant boundaries before real writes. External input is untrusted. Fix design gaps in the canonical register before expanding scope; do not invent canonical fields or infer coverage from sample data. No real service deployment implied. Prototype acceptance and build evidence go in the linked application review.
