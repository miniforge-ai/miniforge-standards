# docs: rule 210 tags every green main commit stable, as Polylith's guide does

## Overview

Rule 210 now follows Polylith's own tagging guide. CI tags each main-branch commit that passes every check.
The rule used to allow a stable tag only after a dogfooding run, and never on every merge.

## Motivation

1. Polylith uses a stable tag for one thing: deciding what changed, so `poly test` can skip the rest. Its guide
   calls a workspace stable when all code compiles, all tests pass and `poly check` succeeds. It recommends
   that CI mark each successful build.
2. The old rule asked for more than that, so tags were rare. In miniforge the newest one fell 2,206 commits
   behind main, and every pull request tested all ten projects.
3. The owner decided on 2026-12-13 to follow the guide:
   <https://github.com/polyfy/polylith/blob/master/doc/tagging.adoc>

## Layer

Documentation: one rule.

## Changes in Detail

`languages/clojure.mdc`, "Polylith stability tagging":

1. Defines stable by the guide's three conditions.
2. Has CI tag each passing main commit under its own `stable-` name. People may add their own tags.
3. Asks for the guide's anchored pattern, `^stable-.*`. Poly 0.2.21 applies the pattern with `re-find` to each
   name on a commit that has a tag (`git/tag.clj`, `matching-tag`), and those names include branches.
4. Drops the fixed `stable-YYYYMMDD` format and the dogfooding condition. It says a stable tag approves nothing
   for release, so release checks stay with release tags.

`frameworks/polylith-composition.mdc` and `frameworks/polylith-tool.mdc` already ask for scope "relative to a
stable tag", with no rule on when to tag. They need no change.

## Testing Plan

Docs only. Each claim was checked against the guide's text and poly 0.2.21's `git/tag.clj`.

## Deployment Plan

Merges to `main`. Miniforge picks it up with its next standards pin, along with miniforge-ai/miniforge#2798,
which adds the CI job and amends N1 § 4.2.2.

## Related Issues/PRs

1. miniforge-ai/miniforge#2798: the CI job that writes the tags.

## Checklist

- [x] Wording matches Polylith's guide
- [x] No other rule in this repo contradicts it
