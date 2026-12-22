# CI/CD — design-system-web

Platform CI contract: [escrow-docs CI_CONTRACT.md](https://github.com/nexum-io/escrow-docs/blob/develop/docs/ops/CI_CONTRACT.md).

## Job graph

| Trigger | Workflow | Jobs |
|---------|----------|------|
| Push or PR → `develop`, `main` | `ci.yml` | `verify` |
| Push → `develop` | `release.yml` | `Version & Publish` (job id `release`) |
| PR opened, edited, reopened or synchronized (any base) | `commit-identity-gate.yml` | `identity-gate` |
| PR opened, edited, reopened or synchronized (any base) | `linear-naming-gate.yml` | `naming-gate` |

`verify` uses Node 22: `npm ci`, `npm run check`, `typecheck`, `test`, `build`, `build-storybook`.
`release.yml` refuses any ref but `refs/heads/develop`, runs `npm run ci:check`, then `changesets/action` v1.9.0: with pending changesets it updates the Version Packages PR (`changeset-release/develop`); after that PR is merged it publishes `@nexum-io` packages to GitHub Packages with `GITHUB_TOKEN`.

## Required check names

| Check name | Source | Required on `develop` |
|------------|--------|-----------------------|
| `identity-gate` | `commit-identity-gate.yml` | yes (ruleset `develop-identity-gate`) |
| `verify` | `ci.yml` | no |
| `naming-gate` | `linear-naming-gate.yml` | no |
| `Version & Publish` | `release.yml` (push only) | no |

Rulesets are GitHub settings, not YAML; re-check them in the repo settings before relying on this table.

## GitHub Environment protection

No GitHub Environments. The repo is public, so Environment required reviewers are available on any plan, but none are configured. **Production Environment approval is not configured** unless a later GitHub settings change is verified outside YAML. `release.yml` expects an owner-created `package-publish` Environment (develop-only branch policy); until then the job is fail-closed to `refs/heads/develop`. Deploy does not wait on Linear issue status (DEV-2543 / DEV-2546).

## Secrets and variables

| Name | Type | Used by |
|------|------|---------|
| `GITHUB_TOKEN` | secret (Actions-provided) | `release` |

No repository secrets or variables are named in YAML beyond `GITHUB_TOKEN`.

## Documented deviations

- Quality job name is `verify`, not `quality`.
- Package release is push-triggered Changesets on `develop`, not a DigitalOcean/Vercel deploy.
- `changesets/action` stays on v1 (v1.9.0) while the repo uses Changesets CLI v2; Dependabot ignores its major updates (DEV-3384).
- GitHub Actions is not permitted to create pull requests in this org, so `changesets/action` cannot open the Version Packages PR itself. Open it once by hand from `changeset-release/develop`; later Release runs update the existing PR.
- `naming-gate` fails on `changeset-release/*` until the bootstrap exempt list includes it (DEV-3385); it is not a required check.
