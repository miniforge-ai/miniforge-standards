# fix(211): "component" in the exception-handling rule means the whole brick

## Overview

Rule 211 decides between `try` and `try+` by whether "the component" uses
slingshot. The rule never says what a component is. A reviewer can read it
as the file's namespace, so a new catch in a namespace without its own
slingshot require looks like it should be plain `try`, even when the brick
around it uses `try+` throughout.

The rule now defines *component* once, near its top: the Polylith brick a
file belongs to, a component or a base, with every namespace in it. A file
in no brick, such as one under `projects/<name>/src` (which the rule's globs
include) or in a repo that is not a Polylith workspace, belongs to the
source tree it sits in. The two agent-behavior lines that test it repeat
that it is the whole brick or source tree.

## Motivation

In a miniforge dogfood run, a task added a catch in
`bases/cli/src/ai/miniforge/cli/workflow_runner/spec_kanban.clj`, a
namespace with no slingshot require, in the `cli` base, whose
`workflow_runner.clj` uses `try+` and `throw+`. Across five review rounds:

1. The reviewer agent approved plain `try`, saying the rule rejects `try+`
   whose catches are class-only "when the namespace has no other slingshot
   use"; the LLM policy judge blocked plain `try`.
2. After a switch to `try+`, the reviewer blocked it on the same reading.
3. In the last round the reviewer read "component" as the brick and asked
   for `try+`.

The namespace reading was behind two of the run's five redirects: the
second review round, where the reviewer blocked `try+` (the judge also
blocked base code there, which miniforge-ai/miniforge#3290 fixes), and the
third, where the judge blocked the plain `try` the task had restored to
satisfy the reviewer.

## Changes in Detail

- `languages/clojure-exception-handling.mdc`: a paragraph after the
  opening statement defines *component* as the whole brick, or for a file
  in no brick the `src` tree it sits in, and says a namespace without its
  own require is in a component with slingshot use when another namespace
  of its component uses slingshot. The agent-behavior lines on rejecting
  class-only `try+` and on exemption (a) say "the whole brick or source
  tree".

No requirement changes: every place already said "component".

## Testing Plan

Reading check: each sentence of the rule that tests "component" (the
default, exemption 1, the class-only `try+` anti-pattern, the two
agent-behavior lines, and the examples) reads the same with "the whole
brick or source tree" in its place. The catalog lines in `index.mdc` and
`CLAUDE.md` ("no-slingshot-dep leaf catch") agree with the definition and
need no change.
The frontmatter, globs and enforcement are unchanged.

## Deployment Plan

Consumers pick it up with their next standards pin bump and compiled pack.

## Related Issues/PRs

The miniforge gate fix from the same dogfood run, which keeps the judge's
findings on base code from blocking, is miniforge-ai/miniforge#3290.

## Checklist

- [x] Frontmatter unchanged
- [x] Wording only; no rule requirement added or removed
