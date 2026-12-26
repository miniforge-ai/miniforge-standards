# ci: Move GitHub Actions to Node.js 24 releases

## Overview

GitHub retired Node.js 20 from its runners on 2026-09-23 and now runs Node.js 20 actions under Node.js 24
with a warning. This change moves each such action in this repository to a release built for Node.js 24.

## Changes in Detail

| Action | From | To |
|---|---|---|
| `peter-evans/repository-dispatch` | v3 | v4.0.1 |

References pinned to a commit stay pinned to a commit. References to a tag stay on a tag.

## Testing Plan

1. Each target release declares `node24` in its `action.yml`, or is a composite action.
2. Each input these workflows pass exists in the target release's `action.yml`.
3. CI on this pull request runs the changed workflows that trigger on pull requests.

These workflows do not run on a pull request: `notify-consumers.yml`. Their first run after merge is their
first test.
