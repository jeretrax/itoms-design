# Goal-to-Work Traceability Chain

**File:** `goal-to-work-traceability-chain.md`  
**Purpose:** Define how the product suite preserves the connection between a company goal, authorized work, and the record of execution. This is a design direction, not a release or a new canonical schema.

## The chain

**Company Goal → Initiative → Charter → Project → Ticket or Task → Time Entries and Notes**

- **Goal** is the desired company outcome. **Initiative** is the organized effort to achieve it.
- **Charter** authorizes a defined body of work under the initiative. An active charter establishes the approved authority, scope, accountable lead or team, resource commitment, and escalation path. One charter may authorize several projects.
- **Project** delivers a bounded result under that authority. **Ticket or Task** tracks an item of execution. **Time Entries and Notes** document what people actually did and what it took. Evidence may be linked at whichever level it supports; closing a ticket does not verify a compliance result.

Read top down to see what the company authorized. Read bottom up to explain why the work was done. This is a chain of links, not a rigid workflow or a requirement that routine support tickets invent a goal, charter, or project.

## Apply it to the suite design initiative

**Company goal:** Connect business decisions to execution and evidence without creating duplicate records or requiring every customer to buy every product.

**Initiative:** Design and build the integrated operations suite. Give it one accountable sponsor and measure whether someone can trace a real decision through to the work and back.

| Charter | What it authorizes |
| --- | --- |
| **Shared Foundation & Traceability** | Common company IDs and scope, sign-in integration, stable links, approval references, cross-product handoff rules, and a common end-to-end acceptance test. This is a charter, not a fifth product. |
| **ITOMS: Governance** | Goals, initiatives, charters, project proposals, approvals, initial delivery commitments, budget and oversight. |
| **WAYWO: Execution** | Delivery projects, detailed staffing and scheduling, tickets and tasks, time and notes, and operational changes. |
| **SOMS: Observation** | Monitoring, tests, and attributable observations. ITOMS can reference permitted evidence; it does not rerun the checks or infer a passing assessment. |
| **MOMS: Marketing Operations** | Marketing plans, activity, and outcomes within its own domain. Link a marketing initiative or approved brief to execution work where that handoff is needed. |

If another product earns its own charter later, give it a distinct job and the same linking contract; don't change the chain to fit the number of products.

## ITOMS is the foundation, not a prerequisite

**ITOMS is the source for shared definitions, company strategy, goals, charters, and approved governance commitments when the suite is connected.** Connected products reference the applicable company, definition or approval version, rather than inventing a competing governance model. The shared platform directory and sign-in remain separate from an ITOMS subscription or runtime dependency.

WAYWO, SOMS, and MOMS each work independently without an ITOMS account, subscription, or running instance. A standalone product can use shared product vocabulary, hold its own operational records, and run its core functions without making live calls to ITOMS. If the company connects ITOMS later, map existing company and record IDs to the shared references without duplicating records or rewriting history. Local operational fields and decisions remain owned by the product that executes the work. Missing or unavailable ITOMS references must be shown honestly; a missing link is not an approval, and an outage must not broaden permissions.

**Standalone acceptance test:** Run the core workflow without ITOMS first. Then connect it, link the existing work to an approved ITOMS charter, and verify that definitions and strategy resolve from ITOMS while the work, time, notes, or observations remain in their original product.

## Build rules

1. **Record authoritative links, not duplicate records.** Persist stable namespaced IDs, company/scope, and the approved charter or decision version at the handoff. ITOMS owns governance approval and the initial delivery commitment; WAYWO owns the execution project and downstream records.
2. **Support both directions.** In ITOMS, an authorized viewer can follow the initiative to its charter, approved project, and authorized delivery summary. In WAYWO, an authorized viewer can follow a ticket or time entry to the project and the governing authorization. Include manual reference links before integrations are available.
3. **Keep approvals and actuals separate.** A draft charter does not authorize work. An approved budget is not posted spending; hours in WAYWO do not revise the approval. Material scope, spend, or delivery commitment changes return to ITOMS for a recorded decision; routine scheduling stays in WAYWO.
4. **Keep links permission-aware and historical.** Check access at both ends; a link is not a grant. Preserve the approval that applied at the time without overwriting it when a charter, scope, or allocation changes.
5. **Allow incomplete chains and standalone work.** Make missing links visible where needed without forcing unrelated support tickets into artificial parents. Repeated handoffs should resolve the same execution record rather than make another copy.

**First acceptance test:** Start with one goal, one initiative, one approved charter, and one approved project in ITOMS. Hand it off to one WAYWO project. Add a task, a time entry, and a note. Verify both directions, access boundaries, and that a later approval change leaves earlier work traceable. Add one authorized SOMS evidence link and one MOMS use case only after the ITOMS–WAYWO path works.

**Related design:** [Work Architecture](work-architecture.md) · [Context Architecture](context-architecture.md) · [ITOMS sitemap](itoms-application-sitemap.md) · [Product boundaries](../../adr/ADR-0011-product-responsibility-boundaries.md).
