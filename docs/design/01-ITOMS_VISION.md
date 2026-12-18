# ITOMS Vision

**Status:** Active product boundary under [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md).  
**Purpose:** Give executives, managers, and GRC teams a clear view of what IT owes the business and what can be proven.

ITOMS is the management and governance product for IT operations. It retains the company, site, asset, resource, service, and responsibility context that makes policy, compliance, evidence and decisions meaningful. It tracks what's expected, adopted, assigned, assessed, and still unresolved across the customer lifecycle; it does not run that lifecycle's technician work.

## Governing vision for the whole ecosystem

For the executive overview and the practical Help Center map, see [Ecosystem Vision and Help](start-here-vision-and-help.md). Use [Shared Definitions Start Here](start-here-shareddefinitions.md) for the glossary and End-User Dictionary.

> **Make IT work meaningful and achievable. Help people separate what matters from the noise, know what they own and what they don't, and do good work without routinely staying late. Help businesses become more productive and profitable while protecting customers and their environments in ways they can demonstrate.**

This is the overriding purpose of ITOMS, WAYWO, SOMS, MOMS, and future related products. It guides what we build, what we decline to build, and how we judge whether something worked. The ITOMS product scope below stays intact; the shared vision does not make ITOMS a prerequisite or move work between products.

- **Make the important work clear and achievable.** Show why it matters, who owns the next decision, what can realistically be done, and what can wait. Prefer fewer real priorities over more notifications, fields or tickets.
- **Stop ownership bleed.** A request, an alert, or helpful advice is not an accepted commitment. State the scope, owner, resources, and handoff when work is accepted. Route work outside the commitment explicitly instead of defaulting to yes. A handoff is not complete until the next owner accepts it.
- **Protect people's time and improve business results.** Reduce rework, repeated explanations, abandoned handoffs and avoidable after-hours interruptions. Make capacity, genuine work delivered, and cost visible so a business can price and staff it fairly, improve margins, and let people go home on time. Don't treat longer hours, more clicks, or more monitoring of staff as productivity.
- **Make stronger security demonstrable.** Keep what was promised, what was observed, and what was actually verified separate. Show the scope, source, date, and exceptions behind material claims. Unknown coverage is not a pass; a closed ticket is not proof that a control works.
- **Keep one language and connect decisions to work.** The [Master Glossary](../../itoms_glossary.html) is the first canonical node in the ecosystem map. The [End-User Dictionary](end-user-dictionary.md) explains the same meanings. The [Goal-to-Work Traceability Chain](goal-to-work-traceability-chain.md) connects why work was authorized to the work and evidence without duplicating records or forcing standalone products to depend on ITOMS.

### Before approving a feature

Name the problem it solves, the people it helps, the product and person who own it, and what it will not own. Explain how the outcome can be demonstrated after deployment. Useful checks include fewer unresolved handoffs, less rework or after-hours work, healthier delivery economics, and stronger evidence that controls work for the claimed scope. Measure the result that fits the feature; don't add collection for its own sake. If a feature adds work, blurs ownership, or cannot show a meaningful benefit, narrow it, hand it to the right product, or don't build it.

## The questions the suite keeps asking

**Is it worth it?** That's the question behind the board discussion, budget request, policy decision, and IT planning meeting. The suite should make those decisions explicit, not quietly turn a business aspiration into an unfunded IT obligation.

| Question | What the system should make clear |
| --- | --- |
| **1. Is it worth doing?** | The business outcome or obligation, the expected value or risk reduction, the alternatives, and what happens if we wait or do nothing. If the obligation is binding, the decision is how to meet it, not whether it can be ignored. |
| **2. What exactly are we committing to?** | Which companies, locations, systems, people, and services are in scope; what's out of scope; what level of service or result is expected; and what would count as done. A goal isn't an open-ended promise. |
| **3. Who can decide, and who has accepted responsibility?** | The sponsor or decision-maker, the accountable delivery owner, what authority they've actually been given, and who handles exceptions. Record that the owner accepted the commitment. Assigning work doesn't confer authority or capacity. |
| **4. What are we backing it with, and what gives way?** | Approved budget or documented existing funding, staff time, tools, dependencies, and the work we'll defer, reduce, or stop if capacity is limited. Record whether the decision is to fund, narrow, defer, decline, or commit. An unbacked request stays a proposal. |
| **5. Are we getting what we agreed to, and is it still worth it?** | Actual cost and effort, delivery against the agreement, usable evidence of the outcome, exceptions or missing proof, and the next decision or review. Reopen the decision when scope, cost, staffing, risk, or results change materially. |

**Working rule:** Record the business decision alongside the [Goal-to-Work Traceability Chain](goal-to-work-traceability-chain.md). ITOMS owns the mandate, limits, funding and decision rights. The delivery product reports the work and actual effort; Finance remains the source for posted expenses. Bring the same decision record back to the next relevant meeting rather than inventing a separate report or approval chain for each audience. If scope, authority, acceptance, or resources are missing, surface what decision is needed instead of silently assigning the gap to IT.

## Core product scope

- Executive and manager dashboards: service commitments, ownership, current/planned/target posture, and actions requiring a decision.
- Company/site context, assets and service relationships, Resource Access Manager for intended access and approvals.
- Policy plans, policy adoption and acknowledgement, compliance plans and versioned framework checklists, audit response preparation, manual evidence, assessment, and risk decisions.

## Product boundary

**WAYWO** owns the PSA and work execution: tickets, queues, dispatch, time, support sessions and change execution. **SOMS** owns monitoring: collection, signals, alerts and technical verification. ITOMS links to authorized status and evidence and can hand off work without owning those consoles. It must remain useful without either integration.
