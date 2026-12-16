<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-tools/v6.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-tools/v6.2.5** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the inputs are placed straight into the run: script through ${{ }} expressions, so they are substituted before the shell parses anything: `CRANE_VERSION=${{ inputs.crane-version }}` (line 32) and `YJ_VERSION=${{ inputs.yj-version }}` (line 45). A value such as `1; malicious-cmd` would run as a command. Fix: map the inputs to env: variables (e.g. CRANE_VERSION: ${{ inputs.crane-version }}) and reference them double-quoted in the script.

Locations:

- `action.yml:32`
- `action.yml:45`

### github-env-injection (severity: high)

`echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"` writes the inherited process env vars HOME and PATH to $GITHUB_ENV without removing newlines first. In a composite action these values come from the calling workflow, and the script reads them without setting them. A value containing a newline could inject extra environment variables (e.g. LD_PRELOAD, BASH_ENV). Fix: build the value first, then run it through `printf '%s' "$value" | tr -d '\n\r'` before writing it.

Locations:

- `action.yml:26`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.crane-version }}" appears directly in run: block of step "Install additional buildpack management tools"; move to env: map

Locations:

- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.yj-version }}" appears directly in run: block of step "Install additional buildpack management tools"; move to env: map

Locations:

- `action.yml:45`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup-tools/action.yml b/setup-tools/action.yml
index f7afab0..6d86ec2 100644
--- a/setup-tools/action.yml
+++ b/setup-tools/action.yml
@@ -15,21 +15,25 @@ inputs:
 runs:
   using: "composite"
   steps:
   - name:  Install additional buildpack management tools
     shell: bash
+    env:
+      INPUT_CRANE_VERSION: ${{ inputs.crane-version }}
+      INPUT_YJ_VERSION: ${{ inputs.yj-version }}
     run:   |
            #!/usr/bin/env bash
 
            set -euo pipefail
 
            mkdir -p "${HOME}"/bin
-           echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"
+           safe_path=$(printf '%s' "${HOME}/bin:${PATH}" | tr -d '\n\r')
+           echo "PATH=${safe_path}" >> "${GITHUB_ENV}"
           
            CRANE_PLATFORM="Linux_x86_64"
            if [ $(arch) = "aarch64" ]; then
               CRANE_PLATFORM="Linux_arm64"
            fi
-           CRANE_VERSION=${{ inputs.crane-version }}
+           CRANE_VERSION="${INPUT_CRANE_VERSION}"
            echo "Installing crane ${CRANE_VERSION}"
            curl \
              --show-error \
@@ -42,7 +46,7 @@ runs:
              "https://github.com/google/go-containerregistry/releases/download/v${CRANE_VERSION}/go-containerregistry_${CRANE_PLATFORM}.tar.gz" \
            | tar -C "${HOME}/bin" -xz crane
 
-           YJ_VERSION=${{ inputs.yj-version }}
+           YJ_VERSION="${INPUT_YJ_VERSION}"
            echo "Installing yj ${YJ_VERSION}"
            YJ_DOWNLOAD_FILENAME="yj-linux"
            if [[ "${YJ_VERSION}" < "5.1.0" ]]; then

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

I fixed all four findings in action.yml. The crane-version and yj-version inputs now go into the step's env: block as INPUT_CRANE_VERSION and INPUT_YJ_VERSION, and the script reads them as double-quoted variables, so neither value is pasted into the script before the shell parses it. Newlines are now stripped from the PATH value before it is written to $GITHUB_ENV. These are the same changes the previous harden made, applied again. I haven't run anything to test the edited action.

