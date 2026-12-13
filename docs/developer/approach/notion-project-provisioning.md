# Notion project provisioning

Client-neutral draft for an MKA project. This approach specifies reproducible manual provisioning; it is not an automated installer. Project authority, access, acceptance and existing content must be established before making changes. The operational project lives in Notion; reconcile reusable, client-neutral changes to Git manually.

## Before provisioning

1. Identify the project, owner and authorized destination; inspect existing project homes, databases, documents and meeting records. Reuse canonical records rather than duplicating them. Record discovery limitations.
2. Verify the effective audience of each source and destination, including inherited access. If safe sharing is uncertain, record minimal source metadata and defer content transfer. Never put client data in the reusable template or fictional fixtures.
3. Establish who can scope milestones, review QA and accept on behalf of stakeholders; do not assume authority from a role or a historical status.

## Minimal structure

- Project home: purpose, owner, boundaries and navigation to the project’s canonical content.
- Manifest: goals, requirements, authority, assumptions and open questions. Separate a governing agreement from plans or drafts.
- Architecture and approach: constraints, design choices and workflow. Add working specifications, decisions and evidence locations as needed.
- Milestone database: title with unique project-local ID, Stage, and project-appropriate Workstream and Sprint. Configure Scoping, Sprint, In Progress, Quality Assurance, Acceptance, Completed and Released. Each milestone identifies scope, requirement, dependencies, work product, independent QA evidence and unchecked stakeholder criteria. No authoritative ordering key.
- Ordered roadmap: the sole authoritative sequence of linked milestones, interspersed as needed with explicitly labeled no-op epic, deadline or meta-milestone markers. Their position alone does not create dependencies or acceptance.
- Source inventory: authority and version, sensitivity, access check, destination and import disposition. Keep source links and label dated snapshots and conversion limitations.

## Existing-project migration

1. Inventory legacy items with original links, status, owner, dates and supporting content; retain original records and uncertainty. Do not equate old completion with stakeholder acceptance.
2. Map every item to milestone scope, supporting knowledge or an explicit defer/retire disposition. Preserve meaningful detail and identify stale or uncertain facts for confirmation.
3. Create outcome-based milestones and observable criteria, with dependencies on milestone pages. Set the roadmap order without duplicating it in the database.
4. Compare the current source inventory to the mapping, check navigation and effective access, and visibly deprecate the old workflow only after the replacement is navigable. Retain history. Record omissions and verification gaps rather than treating a partial check as complete.

## Review and release

Project-specific alpha delegation may permit agent scoping. Internal QA is separate from stakeholder acceptance. The human operator may accept on stakeholders’ behalf; an unmet criterion needs the operator’s explicit exception, rationale and disposition. Release follows a human request and confirmed membership, with a consolidated record and per-milestone evidence. Later work need not wait for acceptance unless dependent on an accepted decision. Follow project-specific agent-test, publication and trigger approval gates.

## Verification

Manually initialize a fresh fictional project without client information. Check navigation, schema, statuses, source links, criterion checkboxes, duplicate-canonical-record risk and effective access. Record actual results and unavailable checks. A walkthrough is not a live test, and a successful fixture is not stakeholder acceptance. Record portable findings separately from Notion-specific adapters. Do not create recurring Git synchronization.
