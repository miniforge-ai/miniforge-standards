<!--
  Title: Miniforge.ai
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# fix(config-as-data): make rule 007 enforcement language-agnostic

## Overview

Rule 007 now asks for a config file and schema in the format the project
language uses, not only EDN and Malli.

## Motivation

The rule is always on and halts a change. Its message told Rust, Python and
Swift projects to move values to EDN with a Malli schema.

## Changes in Detail

- Frontmatter: the description and the enforcement message name the format
  and schema tool for Clojure, Rust, Python, Swift and Rails.
- Body: a table of formats by language, Rust and Python schema examples, and
  neutral wording in the agent steps and anti-patterns.
- `index.mdc`, `CLAUDE.md` and `agents.md`: the summaries of rule 007 match.
- The Clojure examples and the section on formats outside Clojure stay.

## Testing Plan

Parsed the frontmatter as YAML and read the merged rule against main.
Documentation only.

## Deployment Plan

Merge. Consumers pick it up with their next standards pin.

## Related Issues/PRs

- #132, #134, #136, #137 and #138 made the same change to other rules.

## Checklist

- [x] Clojure guidance kept
- [x] No requirement added or removed
