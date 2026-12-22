# CI/CD — design-system-web

Platform CI contract: [escrow-docs CI_CONTRACT.md](https://github.com/nexum-io/escrow-docs/blob/develop/docs/ops/CI_CONTRACT.md).

## Job graph

| Trigger | Workflow | Jobs |
|---------|----------|------|
| Push or PR → `develop`, `main` | `ci.yml` | `verify` |
| Push tag `v*` or `workflow_dispatch` | `publish.yml` | `publish` |
| Push → `develop`, `main` | `release.yml` | `Version & Publish` (job id `release`) |
| PR opened, edited, reopened or synchronized (any base) | `commit-identity-gate.yml` | `identity-gate` |

`verify` uses Node 22: `npm ci`, `npm run check`, `typecheck`, `test`, `build`, `build-storybook`.
`publish` and `release.yml` publish `@nexum-io` packages to GitHub Packages with `GITHUB_TOKEN`.

## Required check names

| Check name | Source | Required on `develop` |
|------------|--------|-----------------------|
| `identity-gate` | `commit-identity-gate.yml` | yes (ruleset `develop-identity-gate`) |
| `verify` | `ci.yml` | no |
| `publish` | `publish.yml` (tag / dispatch only) | no |
| `Version & Publish` | `release.yml` (push only) | no |

Rulesets are GitHub settings, not YAML; re-check them in the repo settings before relying on this table.

## GitHub Environment protection

No GitHub Environments. The repo is public, so Environment required reviewers are available on any plan, but none are configured. **Production Environment approval is not configured** unless a later GitHub settings change is verified outside YAML. Linear naming-gate is the remaining Linear branch convention where that workflow exists. Deploy does not wait on Linear issue status (DEV-2543 / DEV-2546). This repo has no naming-gate workflow on current `origin/develop`.

## Secrets and variables

| Name | Type | Used by |
|------|------|---------|
| `GITHUB_TOKEN` | secret (Actions-provided) | `publish`, `release` |

No repository secrets or variables are named in YAML beyond `GITHUB_TOKEN`.

## Documented deviations

- Quality job name is `verify`, not `quality`.
- No `linear-naming-gate.yml` on current `origin/develop`.
- Package release is push-triggered Changesets on `develop`/`main`, not a DigitalOcean/Vercel deploy.
- `release.yml` pins `changesets/action` v2 (the comment says `# v1`) and passes v1 inputs (`version`, `publish`, `commit`, `title`). Action v2 needs Changesets CLI v3; this repo uses CLI v2. Every `Version & Publish` run on `develop` since 2026-11-15 fails at that step, so pushes neither open a Version Packages PR nor publish.
