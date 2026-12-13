# Agent skills (canonical)

Cross-platform agent skills for mka-bootstrap and solution repos. **Canonical location:** `docs/developer/skills/`.

Platform folders (`.cursor/skills/`, `.github/skills/`, `.claude/skills/`, `.agents/skills/`) contain routing stubs only. Regenerate with `scripts/sync-skill-stubs.sh`.

| Skill | Trigger |
|-------|---------|
| [doc-governance](doc-governance/SKILL.md) | Editing any documentation |
| [milestone-lifecycle](milestone-lifecycle/SKILL.md) | Milestone work or releases |
| [roadmap-maintenance](roadmap-maintenance/SKILL.md) | ROADMAP.md edits |
| [project-bootstrap](project-bootstrap/SKILL.md) | install.sh or publish workflows |
| [trace-requirement-to-evidence](trace-requirement-to-evidence/SKILL.md) | Trace an MKA requirement through milestones, work products, verification and decisions; surface evidence gaps. |
| [promote-working-knowledge](promote-working-knowledge/SKILL.md) | Promote draft knowledge to its authoritative MKA location while preserving provenance, permissions and conflicts. |
| [record-project-decision](record-project-decision/SKILL.md) | Record an MKA decision with authority, alternatives, evidence, consequences and follow-up. |
| [verify-milestone-evidence](verify-milestone-evidence/SKILL.md) | Verify milestone criteria, QA, human acceptance evidence, exceptions and release readiness without making the decision. |

Stack-specific skills may be added as subdirectories here in future releases.
