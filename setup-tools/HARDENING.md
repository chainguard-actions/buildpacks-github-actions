<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-tools/v6.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-tools/v6.3.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are placed straight into the run: script of the composite step 'Install additional buildpack management tools'. Line 32 is `CRANE_VERSION=${{ inputs.crane-version }}` and line 45 is `YJ_VERSION=${{ inputs.yj-version }}`. The values are substituted into the script text before bash parses it, so an input with shell metacharacters, such as `1; malicious-cmd`, runs as a command. Fix: pass each input through an env: variable (for example CRANE_VERSION: ${{ inputs.crane-version }}) and always quote it when expanded.

Locations:

- `action.yml:32`
- `action.yml:45`

### github-env-injection (severity: high)

Case (e): line 26 is `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`. It writes the inherited process env vars PATH and HOME to $GITHUB_ENV. The calling workflow controls these values, and nothing removes newlines first. A value containing a newline could add extra environment variables, such as LD_PRELOAD or BASH_ENV. Fix: run each value through `printf '%s' ... | tr -d '\n\r'` before the write. The better option is to write "${HOME}/bin", sanitized, to $GITHUB_PATH instead.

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

I made all fixes in action.yml, re-applying the previous harden's patch.
- script-injection / static-inline-injection: the crane-version and yj-version inputs are now passed in through the step's env: block (INPUT_CRANE_VERSION, INPUT_YJ_VERSION). The script assigns them quoted instead of pasting the expressions into the run: script.
- github-env-injection: the PATH value is passed through printf '%s' | tr -d '\n\r' to strip newlines before it is written to $GITHUB_ENV.
No other behavior changes. The edits were not run or tested.

