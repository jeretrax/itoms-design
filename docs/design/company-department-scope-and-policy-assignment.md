# Company switching, department scope, and shared policies

**Status:** Accepted design direction; implementation and rollout tracked separately.  
**Decision record:** [DR-014](12-ITOMS_DESIGN_REGISTER.md#dr-014--company-switching-department-scope-and-explicit-policy-assignment).  
**Depends on:** [Context Architecture](context-architecture.md), [GRC Architecture](grc-architecture.md), [System Settings and Information Guard](system-settings-architecture.md), and [ADR-0011: Product Responsibility Boundaries](../../adr/ADR-0011-product-responsibility-boundaries.md).

## Decision at a glance

One primary company owns the installation. A sister company with separate operations is a separate company record. A department or division is a scope within its company, not a second company created for compliance. The header selector changes the active company and scope, not ownership or access. A parent policy can be shared only through explicit assignment of a version to a receiving company or department; the assignment never shares the underlying records or evidence.

## Identity, entitlement, and data

| Concept | Authority and rules |
| --- | --- |
| Installation owner | One designated primary company owns and administers the installation. Ownership and sibling/parent relationships alone grant no operational access. A site is a physical or logical location, not an entitlement. |
| Company and person | The shared directory resolves stable runtime Company IDs and User IDs. Preserve canonical Company (`OBJ-CMP-0001`) and Person (`OBJ-PER-0001`) types; a user's login mapping is not the Person record. Stable IDs are not the same as canonical object type IDs. Display names, domains and PSA customer numbers are labels or external mappings, not identifiers. |
| Sign-in | Pilot authentication uses Microsoft Entra ID and a validated tenant-plus-subject identity mapping. Office/Microsoft 365 is not a product requirement. Sign-in does not imply product entitlement, company membership, department rights, or any approval authority. |
| Company and product | Enable each company separately for ITOMS, WAYWO, SOMS, and MOMS. Use the same Company ID wherever enabled, but retain each product's assignments and permissions. No app is a dependency for operating another. |
| Department and site | Scope eligibility by explicit company-owned department/site/resource membership and assigned permissions. A department can span sites. A site can contain more than one department; site access alone must not grant a restricted department's records. |
| Persistence | Use a database per product with company-scoped records as the default, not a database per department or shared operational tables across apps. Dedicated database isolation is optional. Preserve existing pilot keys until an approved, auditable mapping migrates them. |

The directory and policy model do not change [ADR-0011](../../adr/ADR-0011-product-responsibility-boundaries.md). ITOMS owns governance, policy adoption, and assessments; WAYWO owns technician work; SOMS owns observations and monitoring. Links carry IDs and provenance but never convey source or destination permissions. This note does not promote new first-class objects or alter the canonical registries.

## Selector and authorization

1. The server returns the companies enabled for this product and assigned to the signed-in user. After company selection, it returns only scopes the user is allowed to see. A company-wide view is not an unrestricted rollup: it includes only authorized records. A department-only user does not inherit company-wide access.
2. Resolve company, scope, role and action together for every server read, write, attachment lookup, export, search, dashboard aggregate and cross-product route. Validate that a selected scope belongs to the company and that the target record is within the effective scope. A supplied header, URL, cached selection or guessed ID is not authority. Fail closed for missing, mismatched, revoked or expired access; do not reveal denied company, department, filenames, counts or record existence.
3. When switching, clear or replace scope-bound lists, filters, drafts, metrics and cached state. Do not render a late response from the previous scope. Revalidate any remembered context on load. Preserve draft work only under the original scope and only while its author still has access.
4. Make company administration, department stewardship, policy approval, acknowledgement and assessment separate roles or actions. Capture the actor and effective scope for consequential changes. Neither a portfolio relationship nor a user’s job title expands access.

## Company policies and departmental variation

- Create the policy once. Keep a stable Policy ID and version (`OBJ-POL-0001`). An authorized issuer explicitly assigns a specific version to a named company or scope, with effective date and status. The recipient records adoption or acknowledgement against that exact version; publishing a revision does not silently replace the assigned version.
- A department can add a rule for its own operations, such as a shorter backup or recovery target, a tighter patch cadence, or an availability obligation. A separately approved and dated exception is required to depart from the effective baseline; a department edit must not silently weaken the baseline. Surface conflicts for review and show the effective policy, its source and scope.
- Keep plan applicability, actual implementation (`OBJ-CIM-0001`), observations, evidence (`OBJ-EVD-0001`) and assessment (`OBJ-ASM-0001`) attached to the scope where they arose. Sharing a policy does not copy evidence, make a control pass, calculate a parent posture from one department, or grant access to another company's records.
- A company or department may create an internal policy or improvement plan without adopting a formal framework. Link any work to WAYWO without making it a condition for documenting or assessing the policy in ITOMS.

## Example: a CNC assessment boundary

In a **fictional UPG pilot example**, UPG is one company and CNC is a department scope. A CNC-specific plan can carry tighter backup, availability and access requirements without applying them to unrelated UPG teams. CNC is an organizational starting point, **not an assessment boundary by itself**. The plan must identify the contract/data category and assessment criteria, then explicitly document included people, locations, systems, data flows and external or shared dependencies. Shared identity, endpoint/security management, backup, or vendor services may be in scope under the applicable rules even if their owners sit outside CNC. A dependency link does not grant access to all of another department's records. Use the [DoD Level 2 scoping guide](https://dodcio.defense.gov/Portals/0/Documents/CMMC/ScopingGuideL2v2.pdf) when relevant; this illustration does not determine the applicable level, scope, readiness, or certification for UPG.

A baseline backup policy could be explicitly assigned company-wide, while the CNC addendum tightens restore or availability targets for its workloads. The CNC plan must show what was actually implemented and assessed in its own scope; other departments do not receive CNC’s readiness result.

## Pilot sequence and exit checks

| Step | Deliverable | Exit check |
| --- | --- | --- |
| 1. Company boundary | Existing selector backed by product entitlement and server-resolved company list. | User assigned to both sisters can switch; user assigned to only one cannot see or access the other through the selector, direct URL, API, cache, search, export or aggregate. Check single-company behavior and revoked access. |
| 2. Department boundary | Company-owned department scope and deliberately scoped plans, implementations and evidence. | Exercise CNC-only, company-with-restricted-scope, and explicitly authorized cross-scope users. Reject mismatched IDs, guessed records, attachment links and cross-scope writes. Test a department spanning two sites and a shared dependency that needs review without exposing unrelated data. |
| 3. Explicit policy assignments | Versioned parent baseline, scoped addendum and scoped adoption/acknowledgement. | No assignment means no inherited policy or data. Confirm local evidence stays local, a newer parent version does not overwrite prior adoptions, and conflicting or weaker local rules are not silently effective. |
| 4. Cross-product handoff | Enable the same sister company in WAYWO using the same directory ID; apply the same contract to SOMS and MOMS as they participate. | Opening a link must enforce the receiver's current permissions, even when the source allowed the user to see its own record. Verify that disabling the product entry does not erase another product's history. |

Use fictional pilot records, local tests and a reviewed promotion checklist. Do not enable real company memberships, process controlled customer data, or ship a schema migration just to demonstrate the UI.
