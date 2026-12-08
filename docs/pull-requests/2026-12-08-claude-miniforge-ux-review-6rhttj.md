# feat: Add the UI restraint rule (dewey 060) and a web console brand section

## Overview

New glob-scoped rule `foundations/ui-restraint` (dewey 060). It is the
checklist for any user-facing UI: show only measured status, label sample
data, keep locked features visible with their real structure, and avoid the
decorative tells common in generated UI (slogans, leaked implementation
notes, emoji labels, uppercase eyebrows, a default accent, gradient blobs,
card walls, decorative type).

`design/ux-general.md` drops its "Design Trends (2026)" table, which endorsed
glassmorphism as a "premium/modern product feel", and points to the rule
instead. `design/ux-miniforge.md` gains a web console section that fixes the
console's brand to the miniforge.ai website tokens.

## Motivation

A review of the Miniforge web console and a Thesium app against a public
checklist of LLM UI smells (<https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb>)
found most of the smells in both products. Examples included hardcoded
"live" events, trend arrows with no data behind them, nine decorative
themes, emoji labels and a slogan. `ux-general.md` already covered several
of these, but files in `design/` are not `.mdc` rules. The policy-pack
compiler does not include them, so agents writing UI never received them.
A glob-scoped `.mdc` rule does reach those agents.

Changes to the gist's checklist:

- **Accent:** instead of banning one hue, require one accent with a
  documented source (brand kit or platform accent).
- **Uppercase:** exempt the TUI, where uppercase is a legitimate emphasis
  tool.
- **Leakage:** allow commands and paths on developer surfaces, and
  data-handling disclosures.
- **Truthfulness:** added UI-001 to UI-005, covering measured status only,
  trend comparison windows and honest freshness indicators.
- **Locked features:** stay visible with real structure and dimmed outputs
  rather than being hidden or faked.

## Changes in Detail

1. `foundations/ui-restraint.mdc` (new, dewey 060): globs for CSS, HTML,
   Rails templates, CLJS/CLJC (Fulcro views), JS/MJS, JSX/TSX, Swift,
   `.strings`/`.xcstrings`, Clojure view namespaces, `messages/*.edn`, and
   TUI/CLI directories (`tui/`, `*tui*/`, `cli/`, `*-cli/`). Requirements
   UI-001…UI-030 in four groups (truth, copy, visual, review). A locked
   feature may keep a control that shows a labeled sample; progress
   indicators may animate while work is pending.
2. `design/ux-general.md`: §10 "Design Trends" replaced by "Restraint and
   Truthful Status". The §7 overlay guidance now limits frosted glass to
   top-level overlays and floating panels.
3. `design/ux-miniforge.md`: a third surface (web console) with brand tokens,
   type, theme set and the command/path copy exception. Forge orange is for
   primary-action fills; link text, focus rings and selection marks use
   `#b3410b` / `#ff8a50`, which meet 4.5:1 on every console surface.
4. `index.mdc`, `agents.md`, `CLAUDE.md`: the rule in the tree, tables and
   Dewey list, plus a note that `design/` files have an injected checklist.

## Testing Plan

- Frontmatter follows `meta/rule-format` (dewey, description, `globs` list
  in the same YAML form as `languages/css.mdc`).
- The consuming miniforge repo regenerates its policy pack from this rule in
  a follow-up PR; the compiler output is checked there.
