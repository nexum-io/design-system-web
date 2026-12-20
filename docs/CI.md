# CI/CD — design-system-web

Platform CI contract: [escrow-docs CI_CONTRACT.md](https://github.com/nexum-io/escrow-docs/blob/develop/docs/ops/CI_CONTRACT.md).

## Job graph

| Trigger | Workflow | Jobs |
|---------|----------|------|
| Push or PR → `develop`, `main` | `ci.yml` | `verify` |
| Push tag `v*` or `workflow_dispatch` | `publish.yml` | `publish` |
| Push → `develop`, `main` | `release.yml` | `Version & Publish` (job id `release`) |

`verify` uses Node 22: `npm ci`, `npm run check`, `typecheck`, `test`, `build`, `build-storybook`.
`publish` and `release.yml` publish `@nexum-io` packages to GitHub Packages with `GITHUB_TOKEN`.

## Required check names

| Check name | Source |
|------------|--------|
| `verify` | `ci.yml` |
| `publish` | `publish.yml` (tag / dispatch only) |
| `Version & Publish` | `release.yml` |

This file does not claim that those checks are required on `develop`; org/repo rulesets are not stored in YAML.

## GitHub Environment protection

No GitHub Environments. GitHub Team on private repositories does not offer Environment required reviewers or wait timers. **Production Environment approval is not configured** unless a later GitHub settings change is verified outside YAML. Linear naming-gate is the remaining Linear branch convention where that workflow exists. Deploy does not wait on Linear issue status (DEV-2543 / DEV-2546). This repo has no naming-gate workflow on current `origin/develop`.

## Secrets and variables

| Name | Type | Used by |
|------|------|---------|
| `GITHUB_TOKEN` | secret (Actions-provided) | `publish`, `release` |

No repository secrets or variables are named in YAML beyond `GITHUB_TOKEN`.

## Documented deviations

- Quality job name is `verify`, not `quality`.
- No `linear-naming-gate.yml` on current `origin/develop`.
- Package release is push-triggered Changesets on `develop`/`main`, not a DigitalOcean/Vercel deploy.
