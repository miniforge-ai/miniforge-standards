# feat: Fold the operator's PR review process into the merge gate (dewey 723)

## Overview

Amends `workflows/pr-merge-gate` (dewey 723) so it states the operator's PR
review process exactly: no drafts (mark a draft ready so Copilot reviews it),
adversarial review, standards review, a comment/fix cycle, and green CI. The
rule is `alwaysApply: true`, so every consuming repository's agents get it
through the `standards/miniforge/` submodule.

## Motivation

The operator restated the process on 2026-12-13 for thesium PRs. Three parts
were missing from or in conflict with 723:

- When Copilot does not review, 723 said "do not merge, tell the operator";
  the process says to run an adversarial subagent review instead.
- Comments that arrive after merge had no home; the process says to fix them
  in a follow-up PR.
- CI meant only "green"; the process also requires fixing warnings and
  clearing merge conflicts.

## Changes in Detail

1. `workflows/pr-merge-gate.mdc`: a draft PR is marked ready; gates reordered
   to the operator's order (adversarial, standards, comment/fix cycle, CI);
   gate 3 covers every PR comment and falls back to an adversarial subagent
   when Copilot is not reviewing; gate 4 requires no warnings and no
   conflicts; new "After merge" section; delegation section says where a
   subagent may stand in; one new valid and one widened invalid example.
2. `index.mdc`, `agents.md`, `CLAUDE.md`: summaries of 723 updated to match.

## Testing Plan

Documentation only. Every cross-reference was checked against the repository:
`workflows/code-review-rigor` (720), `foundations/no-dead-code`, `index.mdc`.

## Deployment Plan

Consuming repositories pick up the change when they bump their `standards`
submodule; `notify-consumers` dispatches that.

## Related Issues/PRs

- #140 (introduced dewey 723)
