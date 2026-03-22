# sentinel.yml Reference

Complete field reference for `sentinel.yml`, the configuration file used by git-sentinel.

Generate a scaffold with:
```bash
git-sentinel schema > sentinel.yml
```

## Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `org` | string | *(required)* | GitHub organisation or username that owns the repo |
| `repo` | string | *(required)* | Repository name to create or enforce |
| `visibility` | string | `private` | Repository visibility: `public` or `private` |
| `description` | string | *(none)* | Short description used in GitHub repo metadata and the default generated README |
| `required_reviews` | integer | `0` | Number of required approving reviews before merge into main |
| `delete_branch_on_merge` | boolean | `true` | Auto-delete feature branches after PR merge. Applies to `feature/*`, `fix/*`, `release/*`. Protected branches (`main`, `develop`) are never deleted |
| `require_code_owner_review` | boolean | `false` | Require review from Code Owners before merge. Set to `true` if your repo has a CODEOWNERS file |
| `readme` | string | *(none)* | Path to a README source file. If provided, that file is used as-is. If omitted, a minimal README is generated from name + description + reference links |
| `license` | string | *(none)* | SPDX license key (any key supported by GitHub's licenses API, e.g. `gpl-3.0`, `mit`). If omitted, no LICENSE file is created |
| `collaborators` | list of strings | `[]` | GitHub usernames to add as collaborators on repo creation |
| `templates` | list of strings | `[]` | File paths and/or folder paths to inject into the repo. Folder contents are copied preserving directory structure |

## Planned Fields

| Field | Type | Status | Description |
|---|---|---|---|
| `require_status_checks` | list of strings | Planned | CI check names that must pass before merge (e.g. `ci/build`, `ci/test`). Requires check names to be defined; not yet supported |
