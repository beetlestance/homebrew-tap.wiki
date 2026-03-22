# Best Practices

Best practices enforced and recommended by git-sentinel for GitHub repositories.

## Shared Practices (Public and Private)

These apply identically regardless of repository visibility:

- **Branch strategy**: `main` + `develop`, with `feature/*`, `release/*`, `fix/*` ephemeral branches
- **Merge rules**: squash merge into `develop`, merge commit into `main` from `release-*`
- **Linear git history**: enforced via GitHub Rulesets on both `main` and `develop`
- **Branch protection**: no direct push, no force push, no deletion of `main`/`develop`
- **PR required before merge**: all changes go through a pull request
- **Required reviews**: user-configured via `required_reviews` in `sentinel.yml` (default: `0`)
- **Delete branch on merge**: enabled by default for `feature/*`, `fix/*`, `release/*`
- **PR template**: auto-generated `.github/PULL_REQUEST_TEMPLATE.md` (What / Why / How / Testing / Checklist)
- **GIT_REFERENCE.md**: auto-generated reference with branch strategy, merge rules, common commands, and recovery guide
- **Secrets management**: never commit secrets; use `.gitignore`, env vars, or a vault; rotate immediately if leaked

## Branch Strategy

| Branch | Purpose | Created from | Merges into |
|---|---|---|---|
| `main` | Production-ready code | -- | -- |
| `develop` | Integration branch | `main` | `main` (via `release-*`) |
| `feature/*` | New work | `develop` | `develop` |
| `release/*` | Release stabilization | `develop` | `main` |
| `fix/*` | Bug fixes | `develop` | `develop` |

## Merge Rules

| Target | Allowed source | Merge type |
|---|---|---|
| `develop` | `feature/*`, `fix/*` | Squash merge |
| `main` | `release-*` only | Merge commit |

## Public vs Private Differences

| Concern | Public | Private |
|---|---|---|
| Signed commits | Encouraged | Optional |
| CONTRIBUTING.md | Recommended | Not needed |
| LICENSE | Should always have one | Optional (set `license:` in config or omit) |
| README tone | Badges, install instructions, public-facing | Lean -- repo name, purpose, reference links |

### Signed Commits

Public repos benefit from verified commit identity for supply chain trust. Private repos don't need this by default. git-sentinel does not enforce signatures in either case (out of scope for v1).

### CONTRIBUTING.md

Public repos should include a `CONTRIBUTING.md` covering issue reporting, PR process, branch naming, and code style. Inject one via the `templates:` field. Private repos can skip this since there are no external contributors.

### LICENSE

Public repos should always declare a license. Private repos may or may not need one -- configure via the `license:` field in `sentinel.yml`.

## Enforced vs Recommended

| Practice | Enforced | Recommended |
|---|---|---|
| Linear history | Yes | -- |
| No direct push to protected branches | Yes | -- |
| No force push on protected branches | Yes | -- |
| No deletion of protected branches | Yes | -- |
| PR required before merge | Yes | -- |
| Required reviews (user-configured) | Yes | -- |
| Delete branch on merge | Yes (default on) | -- |
| GIT_REFERENCE.md | Yes (auto-generated) | -- |
| PR template | Yes (auto-generated) | -- |
| Signed commits | -- | Public only |
| CONTRIBUTING.md | -- | Public only |
| No secrets in history | -- | Yes |
