---
name: milestone-lifecycle
description: Guides milestone scoping, implementation, evidence, human acceptance, and close-out. Use for milestone work in Git or Notion.
---

# Milestone Lifecycle

For a Notion project, follow the portable contract and Notion adapter below; repository file paths, shell commands, and Git publishing instructions apply only to their stated Git contexts.

## Use when

- Scoping, implementing, accepting, or closing out an M-### milestone.
- Cutting a release or running publish-to-install.

## Workflow

1. Read `docs/developer/approach/milestone-workflow.md` and `manifest/roadmap-processes.md`.
2. Confirm milestone maps to a BR in `manifest/README.md`.
3. **Scope** — write 3–5 paragraph milestone body; link spec to `docs/developer/`.
4. **Implement** — move to In Progress on ROADMAP; run validation as you go.
5. **Accept** — verify deterministic acceptance criteria (scripts, tests).
6. **Close out** — archive in `release/vX.Y.Z.md`; run `publish-to-install.sh` (maintainers).

## mka-bootstrap maintainer context

On `main`, milestones M-001..M-005 track template product work. Sprint close-out publishes to `install`.

## Guardrails

- Milestones must be objectively verifiable when complete.
- Do not skip harness checks before push (`scripts/test/run-local-harness.sh all`).

## Portable contract

Inputs: requirement, project-specific roadmap, scope, criteria, and available evidence. Output: a linked work product, check results, unresolved gaps, and a proposed stage change. Work products include research, analysis, designs, mock-ups, documents, processes, data models, and software. Stop when a necessary permission or source is unavailable; report checks not performed.

## Notion adapter

Read the project manifest, approach, milestone record, and current evidence. Scope without separate human approval only within explicit alpha delegation. Link work products and evidence; run internal QA in separate review rounds with criterion snapshots, feedback, and results. Do not check stakeholder acceptance boxes for the operator. Move ready work to Acceptance for the human operator's review on stakeholders' behalf. Later milestones may proceed while acceptance is pending unless dependent on an accepted decision.

The operator checks met criteria and marks an accepted milestone Completed. If acceptance includes unmet criteria, leave them unchecked and record the explicit human decision, rationale, authority, date or source, and disposition: an appropriately approved requirement amendment, deferral to a named milestone, or unassigned future work. Do not invent a decision or amendment.

Only on a human release request, confirm its exact scope; validate each Completed milestone's decision, reviewer, criteria, evidence, and exceptions. Ask about missing or conflicting information rather than silently checking criteria. If a milestone is ineligible or unclear, pause and ask whether to resolve it or explicitly confirm a reduced batch; never silently change the requested scope. Create one batch release record with per-milestone details, link it to eligible milestones, move only those to Released, verify every update, and report partial failures. For a retry, inspect the existing record and actual milestone states, revalidate changed evidence and human scope, and complete only missing authorized steps. Append corrections rather than duplicate an existing record; do not claim rollback. A Notion release neither publishes Git nor deploys. Revisit scope approval at beta. Never claim tests, decisions, or publishing without evidence.
