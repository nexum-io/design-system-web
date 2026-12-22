# AGENTS.md — design-system-web

`@nexum-io/design-system` — shared tokens and React components. Owner: Engineering.

Workspace rules: [`../../AGENTS.md`](../../AGENTS.md).

## Verify

```bash
npm ci --ignore-scripts && npm run ci:check
```

`ci:check` runs token `check`, typecheck, and tests. Use `--ignore-scripts` so `prepare` does not rewrite generated tokens before `check`.

Publish path: `.github/workflows/release.yml` on `develop` only. GitHub Environment `package-publish` is not created by agents; until an owner adds it, the release job is fail-closed to `refs/heads/develop`.

## Cross-cutting

**Product** — workspace routing and hard gates: [`../../AGENTS.md`](../../AGENTS.md).
**Workflow** — SDD home, Linear epic/issue, Inspect→Report: [`agent-workflow.md`](../../bootstrap/content/policy/agent-workflow.md). No product docs hub — ask where to file SDD before writing it.
**Standards** — MR size, reuse/`common/`, committees: [`CODING_STANDARDS.md`](../../CODING_STANDARDS.md).
**Linear** — every change needs a Linear issue (`DEV-1234`); branch/MR naming: [`linear-branch-mr-convention.md`](../../bootstrap/content/policy/linear-branch-mr-convention.md).
