# FAQ

Common issues and solutions when using git-sentinel.

---

### `gh api` returns "invalid endpoint" on Windows

**Cause**: MSYS (Git Bash on Windows) automatically rewrites paths that look like Unix paths. A GitHub API path like `/repos/org/name` gets mangled to `C:/Program Files/Git/repos/org/name`.

**Solution**: git-sentinel handles this internally by setting `MSYS_NO_PATHCONV=1` before API calls. If you see this error, make sure you are using the latest version. No user action needed.

---

### `required_status_checks` validation failed

**Cause**: The `require_status_checks` field requires specific CI check names (e.g. `ci/build`), but this feature is not yet supported in git-sentinel.

**Solution**: Status checks are planned for a future release. Remove or comment out `require_status_checks` from your `sentinel.yml` for now.

---

### Push declined due to repository rule violations

**Cause**: This means GitHub Rulesets are working correctly. You are trying to push directly to a protected branch (`main` or `develop`), which is blocked by design.

**Solution**: Create a feature or fix branch, push there, and open a pull request:
```bash
git checkout -b feature/my-change
git push -u origin feature/my-change
# open a PR targeting develop
```

---

### `yq` or `jq` not found

**Cause**: git-sentinel depends on `yq` (YAML parsing) and `jq` (JSON parsing), which are not installed by default on most systems.

**Solution**: Install them with your package manager:
```bash
# macOS
brew install yq jq

# Windows (scoop)
scoop install yq jq

# Ubuntu/Debian
sudo apt install jq
# yq: download from https://github.com/mikefarah/yq/releases
```

---

### Repo already exists on `init`

**Cause**: `git-sentinel init` creates a new repository. If the repo already exists on GitHub, it will fail.

**Solution**: Use `git-sentinel enforce` instead. The `enforce` command updates an existing repository's settings, rulesets, and generated files without recreating it.

---

### CRLF warnings during commit

**Cause**: On Windows, Git may warn about line ending conversions (`LF will be replaced by CRLF`). This can cause inconsistent line endings across platforms.

**Solution**: git-sentinel auto-generates a `.gitattributes` file that normalizes line endings (`* text=auto`). If you see CRLF warnings on a repo that was created before this fix, run `git-sentinel enforce` to regenerate the `.gitattributes` file.
