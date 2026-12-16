<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-pack/v6.2.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-pack/v6.2.4** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve pack version' writes a value taken from untrusted input to $GITHUB_OUTPUT without sanitising it. When the input is set, `version` is copied as-is from PACK_VERSION (`${{ inputs.pack-version }}`) and written with `echo "version=${version}" >> "${GITHUB_OUTPUT}"`. Nothing strips newlines first (no `printf '%s' ... | tr -d '\n\r'`), so a value containing a newline can add extra outputs. The version-file branch is also untrusted and is not passed through the required printf|tr step before the write.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

Step 'Install pack CLI' writes the inherited process env vars HOME and PATH to $GITHUB_ENV without sanitising them: `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`. A composite action inherits these variables from the calling workflow and this script does not set them, so they count as workflow-controlled. No `printf '%s' ... | tr -d '\n\r'` runs before the write, so a newline in the value would add extra environment entries.

Locations:

- `action.yml:89`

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

I fixed both places in action.yml where a value went into a GitHub file with any newlines left in. The 'Resolve pack version' step now strips newlines and carriage returns from the version (using printf | tr) before writing it to $GITHUB_OUTPUT. This covers the pack-version input, the version-file value and the default. The 'Install pack CLI' step does the same to the PATH value built from HOME and PATH before writing it to $GITHUB_ENV. Both changes match the earlier harden's patch, so that patch is re-applied (the prior-fix finding). Nothing was run or tested. Normal values come out unchanged.

