---
name: verify-milestone-evidence
description: Verify milestone criteria, QA, human acceptance evidence, exceptions and release readiness without making the decision.
---

# verify-milestone-evidence

Draft skill; independent validation pending.

## Inputs

Milestone criteria and stage, work products, separate QA rounds, actual human decision, exceptions and intended release set.

## Procedure

1. Read each criterion and supporting artifact; compare scope and evidence to the actual requirement. Report inaccessible content as unknown.
2. Separate internal QA from stakeholder acceptance. Identify reviewer, decision and date only when recorded. Do not check stakeholder boxes or mark Completed based on agent judgment.
3. Leave unmet criteria unchecked; identify an actual human exception, rationale and disposition only if recorded. Do not claim a requirement was amended without authority.
4. On a human release request, compare exact confirmed membership with Completed milestones, evidence and exceptions. Pause for missing or conflicting decisions; do not silently change the set. Prepare a consolidated record and transition only when authorized by the applicable workflow.

## Output and stop

Return a per-criterion evidence map, QA result, decision and gaps. Stop for missing authority, denied sources, ambiguous exceptions or unconfirmed release membership.

## Portability and example

Portable contract: evidence checks and human authority are shared; Notion status and release pages and Git records are adapters. A complete mock-up without a reviewer decision is not stakeholder acceptance.
