# Shared Services Start Here

**Use this page first when building, governing, or using more than one product.** ITOMS, WAYWO, SOMS, and MOMS share terminology and governance references. They do not need a live ITOMS connection to do their standalone jobs.

> **Start with the [governing ecosystem vision](01-ITOMS_VISION.md#governing-vision-for-the-whole-ecosystem):** make work meaningful and achievable, keep commitments and ownership clear, protect people's time, improve business results, and show what security measures actually work. The [Master Glossary](../../itoms_glossary.html) is the first canonical node in the shared design map.

For the overview and the shared help map, start with [Ecosystem Vision and Help](start-here-vision-and-help.md). For shared terminology across guides and applications, use [Shared Definitions Start Here](start-here-shareddefinitions.md).

## Pick your starting point

- **Users:** Open the [End-User Dictionary](end-user-dictionary.md) for plain-language meanings and examples.
- **Management:** Start with the [Goal-to-Work Traceability Chain](goal-to-work-traceability-chain.md) for goals, initiatives, charters, approvals, handoffs and work. Use [product boundaries](../../adr/ADR-0011-product-responsibility-boundaries.md) to see where decisions and records belong.
- **Developers and reviewers:** Read the [ecosystem build rule](../../REPO_START_HERE.md#ecosystem-rule-one-shared-language-independent-products), the [Master Glossary](../../itoms_glossary.html), and the [Context Architecture](context-architecture.md). Use the canonical registry and IDs, not display labels, in shared contracts. See the [app design Start Here](START_HERE.md) for the pattern each product repo follows.

## One meaning, different views

| Reference | What it is for |
| --- | --- |
| [Master Glossary](../../itoms_glossary.html) | Governed product meaning and canonical IDs where assigned. This is the reference for design, APIs, review, and integration. |
| [End-User Dictionary](end-user-dictionary.md) | Plain-language explanations, familiar labels, and examples mapped to the same shared terms. It does not ratify a new meaning. |
| Company IT Terms Glossary | A company's own ratified usage in ITOMS. Keep it distinct from the shared glossary, and apply it only in its authorized company scope. This is a draft app feature, not live. |

## What each app links to

Each product repo should expose `docs/design/START_HERE.md` from its root README. Its local page explains what the app owns, how to get started, and where it hands off. It links back here instead of copying these rules. App-facing Help and Start Here views may present relevant dictionary entries directly when built. Standalone apps may ship a pinned, compatible reference vocabulary; a documentation link must not turn into a runtime dependency or a grant of access.

### Apps without a separate design repo

The app's local `docs/design/START_HERE.md` can be just a pointer. Use an absolute URL to this shared page, list which shared definitions or contracts the app uses, and name who owns the source. Use a normal link to the maintained page for reading. If a build imports a shared schema, package, or contract, pin the provider's tag, release, or commit in the dependency configuration instead of pulling a moving branch.

For an outside provider, link to the provider's authoritative documentation and record its applicable version and any access or license requirements. Don't copy the provider's material into each app or treat it as authority for ITOMS company-specific decisions.
