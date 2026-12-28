<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# fix(715): pre-commit runs a fast test set, not the full suite

## Overview

Rule 715 (`workflows/pre-commit-discipline`) lists what the pre-commit
hook runs, including "**Tests** (full test suite via `bb pre-commit`)".
In miniforge, `bb pre-commit` runs a curated smoke set and Babashka
compatibility checks; CI runs the wider suite. The line now says so.
Wording only; no requirement changes.

**Base branch**: `main`. **Depends on**: nothing.

## Motivation

An agent that trusts the rule treats a passing `bb pre-commit` as a full
test run and skips the suite before pushing. It also misreads a CI test
failure after a green hook as an environment problem, not a test the hook
never ran.

## Changes in Detail

- `workflows/pre-commit-discipline.mdc`, "The pre-commit hook runs": the
  Tests bullet says `bb pre-commit` runs a fast set (in miniforge, a
  curated smoke set and Babashka compatibility checks) and CI runs the
  wider suite.

The other bullets, the frontmatter and the bypass requirements are
unchanged.

## Testing Plan

Each claim checked against miniforge-ai/miniforge `main` (`303de88`):

- **A curated smoke set.** miniforge `bb.edn`: `pre-commit` depends on
  `test:precommit`, "the hand-curated pre-commit smoke set
  (resources/precommit-smoke-tests.edn)".
- **Babashka compatibility checks.** `pre-commit` also depends on
  `test:graalvm`, "Test GraalVM/Babashka compatibility". The
  `pre-commit` `:doc` says "Full test suite runs in CI."
- **CI runs the wider suite.** miniforge `.github/workflows/ci.yml`: pull
  requests run `bb test:since-stable`, the project integration tests and
  the development tests; `main` pushes run the full suite, `bb test:all`
  split into `bb test:poly`, the integration tests and the development
  tests.

`grep -rn "full test suite"` over this repository's rules finds no other
instance.

## Deployment Plan

Consumers pick it up with their next standards pin bump and compiled
pack.

## Related Issues/PRs

- miniforge-ai/miniforge#3542 corrected miniforge's own docs on what
  pre-commit runs.

## Checklist

- [x] Frontmatter unchanged
- [x] Wording only; no rule requirement added or removed
- [x] Every factual claim checked against miniforge `main`
