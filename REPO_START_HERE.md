# ITOMS Repository Start Here

> **Product scope gate:** [ADR-0011](adr/ADR-0011-product-responsibility-boundaries.md) governs what belongs in ITOMS. Archived and cross-product execution designs are reference only. Do not plan, engineer, or backfill WAYWO/SOMS execution capabilities as ITOMS features.

For product navigation, open [ITOMS Design Start Here](docs/design/START_HERE.md). For cross-product language and governance, open [Shared Services Start Here](docs/design/shared-services-start-here.md).

**Purpose before features:** Apply the [governing ecosystem vision and feature approval screen](docs/design/01-ITOMS_VISION.md#governing-vision-for-the-whole-ecosystem) before accepting scope or designing work for any product in the suite.

## Ecosystem rule: one shared language, independent products

> **Before you build:** For any shared concept, use the approved meaning in the [ITOMS Master Glossary](itoms_glossary.html) and its canonical registry. ITOMS is the source for company definitions and strategy when products are connected. This is a design authority, not a requirement to buy ITOMS or call it at runtime.

This rule applies to ITOMS, WAYWO, SOMS, MOMS, and any future product in the suite. Apply it to screens, documentation, schemas, APIs, integrations, reports, tests, and agent instructions.

1. **Look up the concept before creating one.** Reuse its canonical ID where assigned, not its label or a database row ID. A product may use a clearer display label or product-specific alias, but must map it to the shared meaning. A genuinely different concept needs its own reviewed definition; a proposed term does not become canonical just because it appears in a design or pull request.
2. **Keep the glossary layers distinct.** The Master Glossary defines shared product concepts. The Company IT Terms Glossary stores a company's ratified terminology and local usage, scoped to that company and versioned. Local usage must not silently change a shared schema or another company's meaning. Connected products reference the applicable ratified revision where it matters; standalone products can use a pinned, compatible vocabulary without ITOMS.
3. **Don't turn wording into permissions.** The glossary explains terms. Approved policies, rules, scopes and grants control behavior. Publishing or renaming a term cannot grant access, approve spending, change a workflow, or rewrite historical records. Keep the definition and configured rule linked but distinct.
4. **Preserve product ownership.** Use the [Goal-to-Work Traceability Chain](docs/design/goal-to-work-traceability-chain.md) for the handoff. ITOMS owns the connected company's governance definitions, strategy and approval decisions. WAYWO owns execution and time, SOMS owns technical observations, and MOMS owns marketing operations. Link records by stable IDs; do not duplicate them or require a live ITOMS call for standalone core work.
5. **Make the glossary check part of review.** In the work package or pull request, list shared concepts touched, existing IDs or definition links, any local aliases, and the authoritative product. For a change in meaning, ownership, or compatibility, update the design and document the decision and migration before implementing the affected behavior.

**Example:** A WAYWO “Delivery Project” may be the local label for the shared Project concept. WAYWO owns its tasks and time. If connected, it links to the applicable ITOMS charter and approval; it does not redefine Project, replace the charter, or require one to run every standalone project.

## Mandatory read order

Any developer, AI coding assistant, agent, automation, or reviewer working in this repository MUST read these files before creating or changing ITOMS concepts, schema, UI, workflows, or documentation:

1. `REPO_START_HERE.md` — repository operating rules.
2. `ITOMS_CANONICAL_RULES.md` — identity, domain, naming, and relationship rules.
3. `docs/design/README.md` — master design index and reading structure.
4. `docs/design/design-to-implementation-governance.md` — canonical design authority, Engineering Work Packages, traceability, and design-gap escalation.
5. `docs/design/context-architecture.md` — rules for Canonical Data, profiles, operating models, lenses, capabilities, permissions, and Effective Context.
6. `docs/design/work-architecture.md` — rules for Work Functions, flexible Workflows, Work Sessions, guidance, handoffs, exceptions, and outcomes.
7. `docs/design/asset-architecture.md` — rules for explicit ownership, custody, assignment, deployment, provider service hardware, and external-system placement.
8. `docs/design/system-settings-architecture.md` — control-plane configuration, Information Guard, Channels, AI Sentinel, and enforcement rules.
9. `docs/design/local-agent-platform-architecture.md` — trusted endpoint presence, secure device communication, offline operation, local support, controlled execution, and Site Admin Box relationship.
10. `docs/design/control-monitoring-architecture.md` — reusable observation, evaluation, Finding, remediation, verification, Evidence, and posture architecture.
11. `docs/design/grc-architecture.md` — unified Framework, Requirement, Control, implementation, Evidence, Assessment, Finding, Remediation, and posture architecture.
12. `itoms_domains.csv` — canonical Domain registry.
13. `itoms_objects.csv` — canonical Object registry.
14. `itoms_glossary.html` — authoritative human-readable glossary and object library.
15. `itoms_schema.csv` — field-level starter schema/data dictionary.

For IT Visualized / IT Atlas integration, then read `docs/design/canonical-ontology-v1.md`, `docs/design/atlas-itoms-schema-contract-v1.md`, `itoms_relationships.csv`, and `adr/ADR-0010-canonical-ontology-and-atlas-contract.md`. Their proposed status must remain visible. Transport contracts in `contracts/` reference the canonical registries and do not redefine entity fields.

If two files appear to disagree, stop treating the names as authority. Resolve the concept by its permanent ID and update the inconsistent documentation. Permanent IDs are the identity of a concept; display names are labels.

## Non-negotiable rules

- Every first-class ITOMS concept receives a permanent canonical ID.
- A canonical ID is never reused and never changes because a concept is renamed.
- Every first-class object belongs to exactly one **Primary Domain**.
- The Primary Domain is referenced by `PrimaryDomainID`, not by free text.
- `DomainTag` is a stable, compact human-readable label for the domain and is useful in UI, exports, logs, search, and code generation. The ID remains authoritative.
- Cross-object relationships reference canonical IDs, not display names.
- Aliases, former names, UI captions, abbreviations, and vendor-specific names may change without changing canonical identity.
- Archive rather than delete when historical references exist.
- Organization Profile, Operating Model, or Lens changes never delete, replace, or redefine Canonical Data. They may change behavior, visibility, defaults, and presentation only.
- Workflows guide possible progression and must not be assumed to be rigid sequences. Work Session preserves resumable work context independently of Workspace presentation.
- Every Asset has an explicit authoritative Owner. Custody, assignment, location, deployment, service role, management coverage, and external-system placement never implicitly define or change ownership.
- Collection does not imply permission for AI processing, and local processing does not grant information rights. Information Guard policies are restrictive by default.
- Endpoint presence does not imply unrestricted execution. The Local Agent Platform executes only authenticated, scoped capabilities allowed by resolved policy and preserves the canonical Device as the system of record.
- Observation does not imply Finding, Alert, Incident, or Risk. Monitoring conclusions and posture must remain attributable, explainable, and historical.
- Current, Planned, and Target Posture remain distinct. Accepted Remediation may change Planned Posture, but only supported reassessment changes Current Posture.
- The `itoms-design` repository is the canonical design authority. Chat supplies design conversation, Work performs design review and reconciliation, and implementation follows approved bounded Engineering Work Packages.
- Codex and other implementers must not silently invent product behavior. Material design gaps discovered during implementation are escalated into canonical design before the affected scope proceeds.
- Material changes to definitions, ownership, or architecture should be recorded as an ADR/decision record.

## Reserved ID namespaces

| Prefix | Concept class | Example |
|---|---|---|
| `DOM-` | Domain | `DOM-INV-0001` |
| `OBJ-` | Canonical first-class object | `OBJ-AST-0001` |
| `WF-` | Workflow | `WF-AST-0001` |
| `UI-` | UI definition/view | `UI-AST-NEW-0001` |
| `ADR-` | Architecture/decision record | `ADR-0001` |
| `FLD-` | Canonical schema field, when field-level IDs are required | `FLD-AST-0001` |
| `REL-` | Canonical relationship definition, when promoted to metadata | `REL-AST-LOC-0001` |

Prefixes identify the metadata namespace. Runtime database record IDs are separate instance identifiers and may use UUID/ULID keys.

## What counts as a first-class object?

A concept should normally become a first-class object when ITOMS needs to independently identify it, relate other things to it, apply lifecycle/history to it, assign ownership or permissions to it, assess it, attach evidence to it, or refer to it consistently across multiple domains/facets.

Before adding a new object, search `itoms_objects.csv` and the glossary for an existing concept or alias. Do not create a near-duplicate merely because a vendor or screen uses a different name.

## Repository intent

The repository is the canonical machine- and human-readable definition of ITOMS. Code, database migrations, API contracts, UI forms, documentation, AI instructions, test fixtures, and generated artifacts should converge on the same canonical object metadata rather than independently redefining terminology. The design-to-implementation governance rules define how approved design becomes bounded engineering work and how implementation discoveries return for canonical reconciliation.

The foundational design set is indexed in `docs/design/README.md`. New design documents should be placed according to that index instead of introducing a competing root-level naming pattern.
