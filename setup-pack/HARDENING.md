<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-pack/v6.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-pack/v6.2.5** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Resolve pack version' step copies the pack-version input (env PACK_VERSION, from ${{ inputs.pack-version }}) into the shell variable `version` with no changes. It then writes it with `echo "version=${version}" >> "${GITHUB_OUTPUT}"` and never runs `printf '%s' ... | tr -d '\n\r'` first. A value containing a newline can add extra output entries. The pack-version-file branch strips whitespace with tr -d '[:space:]', but the input branch does not.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

The 'Install pack CLI' step writes the inherited process env vars HOME and PATH to GITHUB_ENV with `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`, without the printf '%s' | tr -d '\n\r' step. This script does not set these variables; they come from the calling workflow's environment. Under this check, values inherited from the caller count as untrusted, so a newline in them could inject extra environment entries.

Locations:

- `action.yml:88`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-pack/action.yml b/setup-pack/action.yml
index 558760a..b58ecb2 100644
--- a/setup-pack/action.yml
+++ b/setup-pack/action.yml
@@ -73,7 +73,8 @@ runs:
              version="${DEFAULT_PACK_VERSION}"
            fi
 
-           echo "version=${version}" >> "${GITHUB_OUTPUT}"
+           safe_version="$(printf '%s' "${version}" | tr -d '\n\r')"
+           echo "version=${safe_version}" >> "${GITHUB_OUTPUT}"
 
   - name:  Install pack CLI
     shell: bash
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

I fixed both places in action.yml that wrote values without removing newlines first. This repeats the fix from the previous harden. Nothing was run to test it.

- **Resolve pack version step:** the resolved version is now passed through `printf '%s' | tr -d '\n\r'` before it is written to `$GITHUB_OUTPUT`. Before, a newline in the `pack-version` input could add extra output entries.
- **Install pack CLI step:** the same newline removal now runs on `${HOME}/bin:${PATH}` before the `PATH=` line is added to `$GITHUB_ENV`.

In both steps the cleaned value goes into a variable first and is then written out, so a failure in an earlier command still stops the step under `set -euo pipefail`. No other changes.

