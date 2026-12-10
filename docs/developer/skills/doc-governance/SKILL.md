---
name: doc-governance
description: Classifies and maintains governed project knowledge. Use when creating or editing manifest, architecture, approach, user, or operations documentation in Git or Notion.
---

# Doc Governance

For a Notion project, follow the portable contract and Notion adapter below; repository file paths, shell commands, and Git publishing instructions apply only to their stated Git contexts.

## Use when

- Adding or editing documentation anywhere in the repository.

## Workflow

1. Read `manifest/business-requirements.md` and `manifest/personas.md`.
2. Read `docs/developer/architecture/knowledge-management.md` and `documentation-taxonomy.md`.
3. Place content in the correct layer:
   - **manifest/** — business intent, acceptance criteria
   - **docs/developer/approach/** — workflow and rationale
   - **docs/developer/architecture/** — solution-independent strategy
   - **docs/user/** — complete end-user content
   - **docs/admin/** — operations; link to user docs
4. Update indexes and cross-links.
5. Run `scripts/validate-governance-structure.sh --context main`.

## Guardrails

- Do not duplicate user documentation in admin or developer docs — link instead.
- Keep future themes and unscoped ideas in `manifest/Deep-Backlog.md` as appropriate; repository ROADMAP `##` headings identify milestones.
- Keep milestone bodies on ROADMAP short; link full specs to `docs/developer/`.

## Portable contract

Inputs: project identity, target content, governing manifest, architecture, and approach. Output: a correctly classified change with source links and updated index. Stop when the project, authority, or permissions are unclear; do not interpret inaccessible content as blank.

## Notion adapter

Read the relevant project pages and the current target before editing. Map content to the existing manifest, architecture, approach, working, user, or operations page; use stable page links and update the project index. Preserve existing blocks and human content. Link to the authoritative user page instead of duplicating shared guidance. Escalate contradictory sources. If only a related index is inaccessible, proceed with an independently authorized target edit only when the index is not required to establish authority, placement, or safety; report the missing link, owner if known, and follow-up without claiming full reconciliation. Otherwise stop and ask. A Notion edit does not run repository validation; record which checks actually ran.
