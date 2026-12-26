<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->
# ci: Dependabot checks the workflow actions monthly

## Overview

Adds `.github/dependabot.yml`. Once a month Dependabot looks for new
versions of the actions in `.github/workflows/` and opens one pull
request that bumps them together.

## Motivation

The actions were last moved by hand, in #162. Nothing else keeps them
current.

## Changes in Detail

- `.github/dependabot.yml`: one `github-actions` entry for `/`, checked
  monthly, with every action in one group so a month's bumps arrive as
  one pull request.
- The only `uses:` line pins `peter-evans/repository-dispatch` by commit
  SHA with a `# v4.0.1` comment. Dependabot updates the SHA and the
  comment together.
- No other ecosystem is listed. The repository has no package manifest.

## Testing Plan

1. The file validates against the SchemaStore Dependabot v2 schema.
2. After merge, Insights > Dependency graph > Dependabot lists the
   `github-actions` entry and its last check.

No workflow here runs on a pull request, so this PR has no CI run.

## Deployment Plan

Merge. Dependabot reads the file from the default branch.

Each Dependabot pull request needs a code-owner approval, because
`CODEOWNERS` assigns every path to one owner. Merging one is a push to
`main`, which runs `notify-consumers.yml`.

## Related Issues/PRs

- #162 moved the actions to their Node.js 24 releases by hand.
- The same file is being added to the organization's other
  repositories, one pull request each.

## Checklist

- [x] Add `.github/dependabot.yml`
- [x] Add this PR doc
