# chore: drop a former design partner's ticket key from a PR doc

## Overview

One PR doc carried a former design partner's issue-tracker key in its
filename and as its only related item. The file is renamed without the
key, and the related item now names the stratum-lint PR the doc's
testing plan already cites.

## Motivation

The key identifies the partner. Miniforge and its consuming repos are
removing the partner's names and identifiers. Git history still contains
the old text; this change does not rewrite history.

## Changes in Detail

- `docs/pull-requests/2026-12-09-strict-python-strata-rule.md`: renamed
  from the key-prefixed name. "Related Issues/PRs" names stratum-lint
  PR 32.

## Testing Plan

`git grep` finds no ticket key of the form `PLATFORM-<n>` on this branch.
No rule or tool reads PR docs by filename.

## Deployment Plan

Consumers pick it up with their next standards pin bump; no rule text
changes.

## Related Issues/PRs

The matching miniforge change renames four PR docs the same way.

## Checklist

- [x] No ticket key remains in a filename or in text
