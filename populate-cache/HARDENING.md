<!-- markdownlint-disable -->

# Hardening Report: tobyhs--codemention--populate-cache/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobyhs--codemention--populate-cache/v2.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag instead of full 40-char commit SHA: 'uses: actions/setup-node@v6' and 'uses: actions/cache@v6'.

Locations:

- `action.yml:25`
- `action.yml:29`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned actions/setup-node@v6 to 249970729cb0ef3589644e2896645e5dc5ba9c38 and actions/cache@v6 to 55cc8345863c7cc4c66a329aec7e433d2d1c52a9 in action.yml, keeping the tag as a trailing comment.

