# Publishing @nexum-io/design-system

## Ongoing releases (Changesets)

The only publish path is `.github/workflows/release.yml` on push to `develop`.

```bash
npm run changeset        # record intent
# merge Version Packages PR from Release workflow
```

The Release job installs with `npm ci --ignore-scripts`, then runs `npm run ci:check` (token `check`, typecheck, and tests) before Changesets versions or publishes.

Tag pushes and `workflow_dispatch` are not publish triggers. Version Packages and GitHub Packages publish run only from this Release workflow on `develop`.

## GitHub Environment

Environment `package-publish` does not exist on `nexum-io/design-system-web`. Agents must not create GitHub Environments. An owner should create `package-publish` with a `develop` branch policy and required reviewers, then add `environment: package-publish` to the Release job. Until that Environment exists, the Release job is fail-closed to `refs/heads/develop`.

## Consumer setup

Public repo (no token):

```json
"@nexum-io/design-system": "git+https://github.com/nexum-io/design-system-web.git#v0.1.0"
```

GitHub Packages (semver):

```ini
@nexum-io:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NPM_TOKEN}
```

See README.md for full install instructions.
