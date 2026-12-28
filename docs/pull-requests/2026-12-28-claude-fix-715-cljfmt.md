<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# fix(715): miniforge's pre-commit formats Clojure with cljfmt

## Overview

Rule 715 (`workflows/pre-commit-discipline`) lists what the pre-commit
hook runs. Its Formatting bullet named only markdownlint. Since
miniforge-ai/miniforge#3591, miniforge's `bb pre-commit` also formats
staged Clojure files with cljfmt. The bullet, and the manual validation a
justified bypass requires, now say so. Wording only; no requirement
changes for other repositories.

**Base branch**: `main` (`d41fb2c`). **Depends on**: nothing.

## Motivation

An agent that trusts the rule thinks pre-commit leaves Clojure layout
alone. After a justified bypass in miniforge, it would validate Markdown
formatting by hand and skip Clojure formatting, and CI's
`bb fmt:clj:check` would then fail.

## Changes in Detail

- `workflows/pre-commit-discipline.mdc`, "The pre-commit hook runs": the
  Formatting bullet adds "in miniforge, cljfmt for Clojure as well",
  scoped to miniforge the way the Tests bullet is.
- The same file, "Bypass is Only Allowed When", condition 4: the
  Formatting check adds "in miniforge `bb fmt:clj` for staged Clojure
  files".

- The same file, the bypass commit-message example: its manual-validation
  lines add `Formatting passed: bb fmt:clj (exit code 0, in miniforge)`,
  so an agent that copies the example records the check condition 4
  requires (`meta/rule-format`: example code is normative and must agree
  with the rule).

The frontmatter and the other bullets are unchanged.

## Testing Plan

Each claim checked against miniforge-ai/miniforge `main` (`7d81a24c`):

- **`bb pre-commit` runs cljfmt.** miniforge `bb.edn`: `pre-commit`
  depends on `fmt:clj`, "Format staged Clojure files with cljfmt
  (.cljfmt.edn) and re-stage them".
- **The hook runs `bb pre-commit`.** miniforge `.githooks/pre-commit`
  runs `bb pre-commit` when `bb` is installed.
- **CI checks it.** miniforge's development guidelines: "The Lint job
  runs `bb fmt:clj:check`, which fails when cljfmt would change any
  tracked Clojure file".
- **Only miniforge.** `git grep -i cljfmt` over this repository's rules
  finds no other mention, so the scoping does not contradict another
  rule.

## Deployment Plan

Consumers pick it up with their next standards pin bump and compiled
pack.

## Related Issues/PRs

- miniforge-ai/miniforge#3591 added cljfmt to miniforge's pre-commit and
  CI.
- #165 corrected the Tests bullet of the same list.

## Checklist

- [x] Frontmatter unchanged
- [x] Wording only; no rule requirement added for other repositories
- [x] Every factual claim checked against miniforge `main`
