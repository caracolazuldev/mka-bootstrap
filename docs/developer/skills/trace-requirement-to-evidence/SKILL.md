---
name: trace-requirement-to-evidence
description: Trace an MKA requirement through milestones, work products, verification and decisions; surface evidence gaps.
---

# trace-requirement-to-evidence

Draft skill; independent validation pending.

## Inputs

The project, authoritative requirement, milestone, work product, source records, verification evidence and any human decision.

## Procedure

1. Identify the precise requirement and its authority. Distinguish approved obligations from drafts and assumptions; resolve project identity and access first.
2. Link requirement → milestone → work product → verification or internal QA → human decision and release where applicable. Mark missing links unknown; retain source, version and conflicting evidence.
3. Check that the evidence actually addresses the criterion. A draft, test, stakeholder decision and release are distinct; do not infer one from another.
4. Report gaps, unresolved owners and next actions. A link alone does not prove validity or authorize acceptance.

## Output and stop

Return a compact trace, authority, actual checks and gaps. Stop when authority, destination safety or access cannot be established.

## Portability and examples

Portable contract: traceability and authority are independent of platform. A Git adapter uses repository links; a Notion adapter uses page links or relations and checks inherited access. For a service design, link the stakeholder need, mock-up and review. A denied source is unknown, not a finding.
