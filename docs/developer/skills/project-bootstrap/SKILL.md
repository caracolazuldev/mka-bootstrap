---
name: project-bootstrap
description: Guides project provisioning. Use for Notion project setup or the repository-specific install and publish workflows.
---

# Project Bootstrap

For a Notion project, follow the portable contract and Notion adapter below; repository file paths, shell commands, and Git publishing instructions apply only to their stated Git contexts.

## Use when

- Consumer: bootstrapping a new solution from the `install` branch.
- Maintainer: publishing template updates from `main` to `install`.

## Consumer workflow (install branch)

```bash
./install.sh
# or non-interactive:
./install.sh --yes --solution-url <url> --project-name "My Project"
```

Results:
- `origin` → solution repo
- `project-bootstrap` → mka-bootstrap
- `install.sh` removed
- README from solution-README.md.stub with tokens resolved

## Maintainer workflow (main branch)

```bash
./scripts/publish-to-install.sh
git push origin main install
```

**Never run `./install.sh` on `main`** except in `.local-test/` harness.

## Branch context

| Branch | Role |
|--------|------|
| `main` | Template development; live ROADMAP |
| `install` | Consumer clone surface |
| Solution `main` | Day-to-day project work after install |

## Local testing

`./scripts/test/run-local-harness.sh all` — offline bare-repo validation.

## Portable contract

Inputs: project purpose, authorized destination, access boundaries, and source template/version. Output: one navigable project structure with verified required locations and links. Stop on ambiguous ownership, duplicate existing project, denied permissions, or conflicting source versions.

## Notion provisioning adapter

Confirm project identity, ownership, source version, authorized parent and effective access; check for an existing structure and inspect relevant database schemas. Reuse an existing project only after confirming identity, authority and required access. Treat unknown access as unknown and stop before dependent actions. Create only necessary project knowledge layers, milestone tracking, and links to approved skills; preserve existing relevant material. Verify structure and effective access, and report partial failures. Link the template source and version. This is a Notion operation: it neither runs `install.sh` nor configures Git remotes or publishes branches. Reconciliation with Git is manual. Do not copy client content into a reusable template.

On the `notion` branch, do not run the maintainer publish-to-install workflow. The repository harness checks out and modifies branches; run it only in a disposable isolated copy after verifying its side effects.
