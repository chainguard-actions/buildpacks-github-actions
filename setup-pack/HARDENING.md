<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-pack/v6.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-pack/v6.3.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve pack version' writes `echo "version=${version}" >> "${GITHUB_OUTPUT}"`. When `pack-version` is set, `version` comes straight from inputs.pack-version (through env PACK_VERSION) and is never sanitized. A value containing a newline can inject extra output entries. Only the pack-version-file branch strips whitespace. Fix: run `version=$(printf '%s' "$version" | tr -d '\n\r')` right before the write.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

Step 'Install pack CLI' writes `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`. HOME and PATH are inherited process env vars that this script does not set itself. In a composite action the calling workflow can set them, so they count as workflow-controlled. The value goes to GITHUB_ENV without the `printf '%s' ... | tr -d '\n\r'` step, which allows newline injection of arbitrary environment variables. Fix: sanitize the value before writing it, or write "${HOME}/bin" to GITHUB_PATH after sanitizing it.

Locations:

- `action.yml:88`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-pack/action.yml b/setup-pack/action.yml
index 2c513cd..371210f 100644
--- a/setup-pack/action.yml
+++ b/setup-pack/action.yml
@@ -73,6 +73,7 @@ runs:
              version="${DEFAULT_PACK_VERSION}"
            fi
 
+           version="$(printf '%s' "${version}" | tr -d '\n\r')"
            echo "version=${version}" >> "${GITHUB_OUTPUT}"
 
   - name:  Install pack CLI
@@ -85,7 +86,8 @@ runs:
            set -euo pipefail
 
            mkdir -p "${HOME}"/bin
-           echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"
+           safe_path="$(printf '%s' "${HOME}/bin:${PATH}" | tr -d '\n\r')"
+           echo "PATH=${safe_path}" >> "${GITHUB_ENV}"
 
            PLATFORM="linux"
            if [ "$(arch)" = "aarch64" ]; then

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I made both edits in action.yml, so the prior-fix patch is back in place. Nothing was run to test them.

1. 'Resolve pack version' step: the version is now stripped of newline and carriage-return characters (printf | tr -d '\n\r') just before it is written to GITHUB_OUTPUT. Before, a pack-version input containing a newline could add extra output entries.
2. 'Install pack CLI' step: the HOME/bin:PATH value is stripped the same way into safe_path, and only then written to GITHUB_ENV. Before, a newline in HOME or PATH, which the calling workflow can set, could add other environment variables.

Both steps run with pipefail set, so a failing command in either pipeline still stops the step.

