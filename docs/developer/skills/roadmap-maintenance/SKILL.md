---
name: roadmap-maintenance
description: Maintains milestone identity, stage, and backlog boundaries. Use when updating a Git roadmap or a Notion milestone database.
---

# Roadmap Maintenance

For a Notion project, follow the portable contract and Notion adapter below; repository file paths, shell commands, and Git publishing instructions apply only to their stated Git contexts.

## Use when

- Adding, moving, or editing milestones on ROADMAP.md.
- Promoting items from Deep Backlog to scoped milestones.

## ROADMAP format

```markdown
# ── Completed ──
# ── Acceptance ──
# ── Quality Assurance ──
# ── In Progress ──
# ── Sprint ──
# ── Scoping ──

## M-### Milestone title
```

## Rules

1. Milestones are `## M-### Title` only — never epics.
2. Stage markers are `# ── Stage ──` dividers, not milestone headings.
3. Milestones belong to the stage **above** the next marker below them.
4. Order top-to-bottom: Completed → Acceptance → QA → In Progress → Sprint → Scoping.
5. Keep bodies short; link specs to `docs/developer/`.
6. Epics stay in `manifest/Deep-Backlog.md` until scoped as M-###.

## Validation

`scripts/validate-governance-structure.sh --context main` checks M-### presence on maintainer ROADMAP.

## Portable contract

Inputs: project roadmap, manifest requirement, scope, work product, and acceptance criteria. Output: a uniquely identified milestone or explicit blocker. Keep epics in the backlog; never treat an unscoped epic as a milestone. Stop if project scope, IDs, stage mapping, or authority is ambiguous.

## Notion adapter

Use the project milestone database's configured Stage property rather than parsing Markdown dividers. Inspect the schema and existing IDs before creating a record. Link the requirement, scope, criteria, and evidence in the milestone; keep its identifier stable and project-local. During alpha, scope may proceed without separate human approval only where the operator has explicitly delegated that authority and within its boundaries. Human acceptance can be batched at sprint close and is not required before starting the next milestone unless a dependency requires an accepted decision. Only a human-accepted item may move to Completed; Released is distinct from Completed where configured. Never treat a filtered view as a security boundary.
