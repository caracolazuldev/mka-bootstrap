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

1. Repository roadmap milestone headings use `## M-### Title`.
2. Stage markers are `# ── Stage ──` dividers, not milestone headings.
3. Milestones belong to the stage **above** the next marker below them.
4. Order top-to-bottom: Completed → Acceptance → QA → In Progress → Sprint → Scoping.
5. Keep bodies short; link specs to `docs/developer/`.
6. Keep future themes and unscoped ideas in `manifest/Deep-Backlog.md` as appropriate; milestone details may be drafted in Scoping.
7. Place standalone blockquote markers between milestone entries to express sequence or context: `> [Epic] Name`, `> [Deadline] Name — YYYY-MM-DD`, or `> [Meta-milestone] Name`. Put them outside milestone bodies. A marker is not an M-### milestone and does not create work, a stage transition, acceptance, or release. Link the source of a deadline when known; a deadline may still represent a real obligation. Position alone does not establish dependencies or group membership.

## Validation

`scripts/validate-governance-structure.sh --context main` checks M-### presence on maintainer ROADMAP.

## Portable contract

Inputs: project roadmap, manifest requirement, scope, work product, and acceptance criteria. Output: a uniquely identified milestone or explicit blocker. Keep unscoped ideas in the project backlog as appropriate and refine milestone scope and observable criteria before committing to implementation, subject to project rules. Where workstreams are used, treat them as project-defined groupings of related milestones, not as hierarchy, dependencies, or approval. A roadmap may also interleave labeled no-op epic, deadline, or meta-milestone markers with milestone references. Markers do not themselves create work or confer stage, acceptance, or release; a deadline may still express a real obligation. Position does not establish dependencies or automatic membership. Follow the project’s defined representation; do not assume every epic is a milestone or require an Epic type. Stop if project scope, IDs, stage mapping, or authority is ambiguous.

## Notion adapter

Use the project milestone database's configured Stage property rather than parsing Markdown dividers. Where the project uses a manually ordered roadmap page, place milestone mentions and labeled marker bullets there; keep markers outside the milestone database and milestone QA, acceptance, and release. Maintain and reconcile the sequence manually against the database; record dependencies on milestones, not by position. Inspect the schema and existing IDs before creating a record. Where configured, use the project-defined Workstream property and options as groupings independent of Stage and Sprint; do not invent options or assign a category when unclear. Link the requirement, scope, criteria, and evidence in the milestone; keep its identifier stable and project-local. During alpha, scope may proceed without separate human approval only where the operator has explicitly delegated that authority and within its boundaries. Human acceptance can be batched at sprint close and is not required before starting the next milestone unless a dependency requires an accepted decision. Only a human-accepted item may move to Completed; Released is distinct from Completed where configured. Never treat a filtered view as a security boundary.
