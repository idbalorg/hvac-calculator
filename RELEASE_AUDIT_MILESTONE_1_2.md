# Milestones 1–2: Repository Stabilization and Baseline

Audit date: 2026-12-02

## Branch audit

Repository: idbalorg/hvac-calculator

Intended long-lived branches:
- development
- production

Observed branches at audit:
- development
- production
- codex/fix-validation-group-results
- engineering-core-v2-duct-network
- stage50-engineering-approval-integration

Branch comparison:
- production and development are diverged
- development is 232 commits ahead
- development is 18 commits behind
- merge base: ea7d4a3821409e366952d1a77a0686a26789437
- production head: 8c25d76e887d096dab38e34945a5163a58c10134

## Safety decision

Do not merge development into production until the 18 production-only commits have been reviewed and reconciled. Do not delete the three extra branches until their unique commits have been inspected and any required work preserved.

The available GitHub integration in this audit session does not expose branch deletion. Local Git cleanup commands are provided below, but have not been run.

## Local branch cleanup

After reviewing branch differences and confirming backups:

```bash
git fetch origin --prune
git branch -a
git log --oneline --left-right origin/production...origin/development

# Delete obsolete remote branches only after reviewing their unique commits:
git push origin --delete codex/fix-validation-group-results
git push origin --delete engineering-core-v2-duct-network
git push origin --delete stage50-engineering-approval-integration

git fetch origin --prune
```

## Milestone 2 validation baseline

The app package defines:
- npm run validate: node src/validation/runValidation.js
- npm run build: vite build
- npm run lint: eslint .

Required local baseline:

```bash
cd mep-ai-calculator
npm ci
npm run validate
npm run build
npm run lint
```

## Execution status

The repository could not be cloned in this execution environment because DNS resolution for github.com failed. Therefore npm validation, build and lint were not executed locally in this audit.

The latest available commit status for the development validation commit showed Vercel success. This is a deployment status, not proof that the engineering validation suite or production build passed.

The GitHub workflow file `.github/workflows/engineering-validation.yml` is configured to run `npm ci`, `npm run validate` and `npm run build` on pushes and pull requests targeting development or production. A current completed GitHub Actions run was not available through the tools used in this audit.

## Exit status

- Branch inventory: complete
- Branch cleanup: blocked pending review and branch-delete access/local Git
- Production/development reconciliation: blocked; branches diverged
- Validation command inventory: complete
- Local validate/build/lint: not run
- CI validate/build: not confirmed
- Production release: not attempted
