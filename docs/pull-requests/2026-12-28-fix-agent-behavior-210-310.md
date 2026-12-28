<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# fix(210, 310): the agent-behavior text leads with what review blocks on

## Overview

Rule 210 (`languages/clojure`) gets a rewritten `## Agent behavior`
section. Rule 310 (`frameworks/polylith`) gets one for the first time.
Each leads with the requirements a reviewer blocks on. Wording only; no
requirement changes.

**Base branch**: `main`. **Depends on**: nothing. Proposal:
miniforge-ai/miniforge-standards#166.

## Motivation

A consumer that puts rules in an implementing agent's prompt sends each
rule's `## Agent behavior` section. A rule without one sends its first
paragraph (`meta/rule-format`, Agent behavior, item 4). Miniforge keeps
the first three list items of that section, up to 500 characters. Its
reviewer reads the whole rule body.

Rule 210's section covered layer headings only, and numbered its items
`1)`. Miniforge's compiler does not read `1)` as a list item. It kept the
two `-` items nested under item 4, so the implementer's whole text for
rule 210 was the interface-file exception. Rule 310 had no section, so
its first paragraph, the four brick kinds, was sent.

Miniforge dogfood run `25565635` (2026-12-28) failed review three times
on a change its reviewer judged correct in the end. Five of its six
blocking findings cited rule 210 or rule 310 in new test code. The
implementer had been sent none of the clauses cited. Each rewrite fixed
one finding and broke another clause of the same rule.

## Changes in Detail

- `languages/clojure.mdc`, `## Agent behavior`:
  - Items are numbered `1.`.
  - Item 1 is the one-line rule for inline expressions. Item 2 says tests
    are not exempt. Both restate "Inline expressions: extract anything
    that grows".
  - Item 3 holds the layer rules that were items 1 to 3, and the split
    signal from item 4.
  - Item 4 is the interface-file exception, which was two bullets nested
    under item 4.
  - Items 5 and 6 are unchanged.
- `frameworks/polylith.mdc`: a new `## Agent behavior` section under the
  title, with three items. They restate "Test Placement by Runtime",
  "Interface-Driven Design" and "Unique Interface Names".

Frontmatter, globs and every other section of both rules are unchanged.

## Testing Plan

Each item checked against the rule body it restates:

- **210, item 1.** Four passages of "Inline expressions":
  - "If the body grows beyond a single, intent-bearing line, extract it
    to a `defn-`".
  - "The same one-line rule applies to `let` binding right-hand sides."
  - "Arm bodies in all three dispatch forms must fit on one expression."
  - "If a value requires computation, compute it in a `let` above the
    map".
- **210, item 2.** The subsection "Test code is not exempt" applies those
  rules to `test/` namespaces.
- **210, item 3.** Two passages of "Per-file stratified design":
  - "A function in Layer N may call functions in Layer ≤ N".
  - "a file wanting a fourth band is the signal to split the namespace".
- **310, item 1.** Three lines of "Test Placement by Runtime":
  - "< 100ms runtime → Place in `components/<name>/test/`".
  - "≥ 100ms runtime → Place in `projects/<name>/test/`".
  - "Integration tests = slow, with I/O, dependencies → projects".
- **310, item 2.** "Components depend only on other component interfaces,
  never internals".
- **310, item 3.** Two passages of "Unique Interface Names":
  - "Components MUST NOT overload the same interface name."
  - "the fix is to rename interfaces, not to add a profile".

What Miniforge's compiler keeps, from `extract-agent-behavior`
(`policy-pack.mdc-compiler.agent-behavior`, miniforge `20dee4998`) run on
the two files of this branch:

- 210: items 1 to 3 whole, 487 characters. Before: the two nested
  exception bullets.
- 310: its three items whole, 430 characters. Before: the four brick
  kinds.

## Deployment Plan

Consumers pick it up with their next standards pin bump and compiled
pack (in miniforge, `bb standards:pack`).

## Related Issues/PRs

- miniforge-ai/miniforge-standards#166, the proposal.
- miniforge `specs/normative/N13-delta-rule-graph-delivery.md` §2.2
  measures the same gap between implementer and reviewer rule text.

## Checklist

- [x] Frontmatter unchanged
- [x] Wording only; no rule requirement added or removed
- [x] Every item checked against the rule body
- [x] The compiled directive checked with miniforge's compiler
