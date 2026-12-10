# Notion branch boundaries

The `notion` branch develops a Notion-native MKA toolkit in parallel with other collaboration solutions. Project operations, milestone state, evidence, and human acceptance live in the Notion project; this branch holds reusable, client-free template artifacts.

## Reconciliation

Transfer changes manually. Identify the source revision and destination, inspect the diff and conflicts, exclude client material, obtain required review, apply the change, and record verification. Never set up a recurring Git synchronization. Do not run the `install` publishing workflow from `notion`.

## Portability

Separate platform-neutral domain rules and output contracts from adapters for storage, permissions, triggers, and tooling. Share where useful; preserve platform-specific implementations when equivalence would be misleading.

## Alpha workflow

The agent may scope milestones during alpha within explicit operator delegation. Internal QA is separate from stakeholder acceptance: the human operator reviews on stakeholders’ behalf, checks met criteria, and marks accepted milestones Completed. Unmet criteria stay unchecked and require an explicit human exception and disposition. On a human release request, validate the exact batch and create one consolidated record with per-milestone decisions and evidence; only eligible milestones move to Released. A Notion release does not push or deploy. Pending acceptance does not prevent work on later milestones unless a dependency requires an accepted decision. Implementation includes analysis, designs, mock-ups, documents, processes, and software.

## Disposition of inherited pilot material

- Removed: the inherited collaboration pilot roadmap entry (`ROADMAP.md`), contract section (`manifest/pilot-acceptance-contracts.md`), and portfolio section (`missives/2026-07-27-pilot-project-portfolio.md`); that work belongs to a parallel solution.
- Adapted: `AGENTS.md` and `.cursor/rules/branch-context.mdc` (routing), `manifest/business-requirements.md` and `manifest/README.md` (contract scope), plus historical portfolio, close-out, and release references.
- Retained: shared MKA taxonomy, governance skills, the PM/implementation and meeting-secretary material, and existing scripts for their original contexts. The original history is preserved; neither `main` nor `install` is modified.
