# fix: the 740 scan skips the fixtures the rule exempts

## Overview

`workflows/bb-over-shell` (740) exempts fixtures and example repos,
naming miniforge's `examples/demo-polyglot-repo/`. Its content scan did
not. That fixture's `scripts/setup.sh` is a bash script with no `bb`, so
the scan flagged it, and the rule's `hard-halt` blocked any gate that
checked it.

This PR adds an `excludeGlobs` frontmatter key. Rule 740 uses it to skip
the demo polyglot repo and `fixtures/` directories. `meta/rule-format`
documents the key.

## Motivation

A rule's `globs` can only include paths, so a scan had no way to honor a
carve-out written in the rule body. Copilot found this on
miniforge-ai/miniforge#2688, the PR that compiles 740 into miniforge's
policy pack. miniforge adds `excludeGlobs` support in the same PR.

## Changes in Detail

| File | Change |
|------|--------|
| `workflows/bb-over-shell.mdc` | `excludeGlobs` lists `examples/demo-polyglot-repo/**` and `**/fixtures/**`. The body says the scan skips them and still scans the rest of `examples/`. |
| `meta/rule-format.mdc` | Documents `excludeGlobs`. |

Editors that attach rules by `globs` ignore the new key, so rule
injection does not change.

## Testing Plan

The globs were checked with Babashka against miniforge's gate matcher
(`policy-pack.registry.support/glob-matches?`) and the compliance
scanner's `java.nio` matcher:

| Path | Gate | Scanner |
|------|------|---------|
| `examples/demo-polyglot-repo/scripts/setup.sh` | skipped | skipped |
| `examples/demo-polyglot-repo/run-demo.sh` | skipped | skipped |
| `components/x/test/fixtures/run.sh` | skipped | skipped |
| `examples/demo/run-demo.sh` | scanned | scanned |
| `scripts/build.sh` | scanned | scanned |
| `fixtures/run.sh` | skipped | scanned |

The last row differs because the `java.nio` matcher needs a directory
before `**/`. That matcher misses a top-level `build.sh` under `**/*.sh`
for the same reason.
