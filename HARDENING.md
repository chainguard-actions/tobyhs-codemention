<!-- markdownlint-disable -->

# Hardening Report: tobyhs--codemention/v1.5.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobyhs--codemention/v1.5.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: a GitHub Actions expression is placed directly inside a run: block. Offending line: `run: cp ${{ github.action_path }}/package-lock.json codemention-package-lock.json`. Fix: use the quoted env var form instead, e.g. `cp "$GITHUB_ACTION_PATH/package-lock.json" codemention-package-lock.json`.

Locations:

- `action.yml:15`

### unpinned-uses (severity: high)

A composite step points to an action by a version tag instead of a full 40-character commit SHA: `uses: actions/cache@v5`.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 401aa85..e3eb74d 100644
--- a/action.yml
+++ b/action.yml
@@ -1,20 +1,35 @@
 name: codemention
 description: Mentions people who subscribe to file changes on pull requests
 author: Toby Hsieh
-
 inputs:
   githubToken:
     required: true
     description: GitHub API token
-
 runs:
   using: composite
   steps:
     # We need to copy codemention's package-lock.json into the workspace
     # because hashFiles only works on files inside the workspace.
-    - run: cp ${{ github.action_path }}/package-lock.json codemention-package-lock.json
+    - run: cp "$GITHUB_ACTION_PATH/package-lock.json" codemention-package-lock.json
       shell: bash
     - uses: actions/cache@v5
       id: cache-node-modules
       with:
         path: ${{ github.action_path }}/node_modules

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, prior-fix

**Notes:**

Changed the copy command to `cp "$GITHUB_ACTION_PATH/package-lock.json" ...` so it uses the environment variable instead of a ${{ }} expression (the earlier harden had made the same change). Pinned actions/cache@v5 to caa296126883cff596d87d8935842f9db880ef25, the SHA lookup_action_sha returned for v5. The remaining ${{ }} uses (working-directory, with:, env:) are not shell scripts, so I left them as they were. I haven't run the action after these edits.

