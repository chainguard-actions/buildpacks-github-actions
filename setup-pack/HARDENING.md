<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-pack/v6.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-pack/v6.2.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve pack version' writes a value taken from untrusted input to $GITHUB_OUTPUT without sanitising it first. When inputs.pack-version is set, it goes through env PACK_VERSION into `version="${PACK_VERSION}"` and then `echo "version=${version}" >> "${GITHUB_OUTPUT}"`. Nothing removes newlines along the way, so a value containing newlines can inject extra outputs. The fix is to run `printf '%s' "$version" | tr -d '\n\r'` right before the write.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

Step 'Install pack CLI' writes inherited process env vars to $GITHUB_ENV without sanitising them: `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`. This is a composite action, so PATH and HOME come from the calling workflow and are not set by this script. They are written without the `printf '%s' ... | tr -d '\n\r'` step, so a newline in either value could inject extra environment variables.

Locations:

- `action.yml:88`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

Fixed both findings in action.yml. 'Resolve pack version' now strips newlines from the resolved version (printf '%s' | tr -d '\n\r') before writing it to $GITHUB_OUTPUT. 'Install pack CLI' strips newlines from the PATH value it builds from HOME and PATH before writing it to $GITHUB_ENV. Each value is captured in a plain assignment with no nested command substitution, so the errexit/pipefail behaviour is the same as upstream's. Nothing else changed, and no tests were run.

