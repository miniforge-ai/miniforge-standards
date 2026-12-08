# fix: dashboard components load UI restraint; the 740 scan passes bb shims

## Overview

Two frontmatter fixes, found while miniforge compiled this repo into its
policy pack (miniforge-ai/miniforge#2688):

- `foundations/ui-restraint` (060) adds the glob `**/*dashboard*/**/*.clj`.
- `workflows/bb-over-shell` (740) no longer hard-halts a thin `bb` shim or
  a `bb` bootstrap.

`meta/rule-format` documents the `detection.multiline` key the second fix
uses.

## Motivation

**060.** The rule's Clojure globs covered `views/` and `views.clj` only.
A dashboard's shared Hiccup components sit outside both, for example
miniforge's `web_dashboard/components/primitives.clj`. That file renders
the dashboard's stat cards. A task that edited only that file never
received the rule.

**740.** The rule hard-halts on a content scan for a shell or Python
shebang. A scan checks one line at a time, so it cannot see whether the
script only invokes `bb`. It flagged the two cases the rule permits: a
thin invocation shim and a `bb` bootstrap. Each compliant shim halted the
gate.

## Changes in Detail

| File | Change |
|------|--------|
| `foundations/ui-restraint.mdc` | Adds the glob `**/*dashboard*/**/*.clj`. |
| `workflows/bb-over-shell.mdc` | Sets `detection.multiline: true`. The pattern flags a file that starts with a shell or Python shebang and never mentions `bb`. The body says what the scan flags and what it leaves to review. |
| `meta/rule-format.mdc` | Documents `detection.multiline`. |

The 740 pattern is
`\A#![^\n]*\b(bash|sh|zsh|python[0-9.]*)\b(?![\s\S]*\bbb\b)`.
A runner without whole-file matching applies it per line. There it
matches any shell or Python shebang line, exactly as the old pattern did,
so an older runner keeps the old behavior.

## Testing Plan

The pattern was run through `java.util.regex` with Babashka, against
whole-file and per-line matching:

| Case | Whole file | Per line |
|------|------------|----------|
| Shell script with no `bb` | flagged | flagged |
| Python script | flagged | flagged |
| `#!/bin/sh` then `exec bb embed:jvm "$@"` | passes | flagged |
| Guard `command -v bb` then `exec bb test` | passes | flagged |
| Bootstrap that installs `bb` | passes | flagged |
| `#!/usr/bin/env bb` | passes | passes |
| `exec bbx run` (not `bb`) | flagged | flagged |

The glob was checked against miniforge's glob matcher
(`policy-pack.registry.support/glob-matches?`). It matches
`components/web-dashboard/src/ai/miniforge/web_dashboard/components/primitives.clj`.

## Deployment Plan

Consumers pick it up when they bump the submodule. miniforge's compiler
gains `detection.multiline` support in the PR that takes this bump.

## Related Issues/PRs

- miniforge-ai/miniforge#2688 — the bump that surfaced both.
- #152 — added `ui-restraint`.

## Checklist

- [x] Frontmatter follows `meta/rule-format`
- [x] Older runners keep the previous 740 behavior
