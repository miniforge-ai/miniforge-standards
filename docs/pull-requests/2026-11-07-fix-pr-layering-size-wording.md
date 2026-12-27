<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# fix(pr-layering): align PR size wording with rule 722

## Overview

Five summaries of the PR size limit now say what rule 722 says.

## Motivation

Rule 722 limits a PR to under 400 lines of meaningful change and does not
count tests. The PR template, `CONTRIBUTING.md`, `CLAUDE.md`, `agents.md`
and `index.mdc` said "lines of diff" or gave no qualifier.

## Changes in Detail

One line in each of the five files. The limit itself does not change.

## Testing Plan

Compared each line with `workflows/pr-layering.mdc`. Documentation only.

## Deployment Plan

Merge. Consumers pick it up with their next standards pin.

## Related Issues/PRs

None.

## Checklist

- [x] Every summary matches rule 722
