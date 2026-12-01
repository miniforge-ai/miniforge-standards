# feat: Ruby on Rails style rule (dewey 280) and Ruby stratified files (dewey 281)

## Overview

Adds `languages/ruby-rails.mdc` (dewey 280), the first Ruby rule in the
catalog. It states how the foundations (stratified design, result handling,
validation boundaries, exceptions as data, config as data, localization) apply
in a Rails application, in the same shape as `languages/python` (220).

Adds `languages/ruby-stratified-files.mdc` (dewey 281), the Ruby mirror of the
per-file Layer-heading rules for Clojure (210), Rust (236) and Swift (241).

## Motivation

The standards cover Clojure, Python, Rust, Swift, JavaScript, CSS and HTML. An
agent working in a Rails repo had no language rule to load, so the foundations
reached it only through Clojure examples. Rails defaults also pull against
several foundations: side effects in model callbacks, `rescue` in controller
actions, business logic in controllers, `hash[:k] || default`. The rule names
the Rails form of each.

## Changes in Detail

- **New rule** `languages/ruby-rails.mdc` (dewey 280, globs `**/*.rb`,
  `**/*.rake`, `**/Gemfile`):
  - Project structure: Rails layout and Zeitwerk naming; strata from
    controllers / jobs down to value objects; one-method services; query
    objects; one facade per domain; build / lint / test / deploy automation as
    `bb.edn` tasks per 740, rake tasks for application operations only.
  - Ruby idioms: frozen string literals, `Data.define` value objects, `fetch`
    for defaults, named methods over multi-line blocks, no string-driven
    dynamic dispatch, no monkey-patching.
  - Naming.
  - Models: record-only callbacks, database constraints behind validations, no
    `default_scope`, no N+1, transactions opened in the service.
  - Controllers and views: thin actions, strong parameters, server-side
    authorization, validation at the entry point, I18n for all prose.
  - Error handling: `Result` / `Anomaly` value objects with `succeeded?` /
    `failed?`, the 005 anomaly vocabulary as symbols, rescue at absolute
    boundaries plus the edge of a service transaction (`RecordInvalid`,
    `RecordNotSaved`, `RecordNotDestroyed`; `requires_new: true`, rescued outside
    the block).
  - Jobs: thin, idempotent, enqueue committed together with the record change
    it depends on.
  - Migrations, configuration, testing, linting.
  - Anti-pattern table, one good example and one invalid example.
- **New rule** `languages/ruby-stratified-files.mdc` (dewey 281, globs
  `**/*.rb`):
  - Marker `# ---- Layer N` (≥4 dashes), Layer 0 first, headings ascending.
  - Strict calls (caller strictly above its same-file callee), lenient
    vocabulary references, ≤3 layers per file.
  - Ruby specifics: `private def` per method because headings fix the order and
    a bare `private` section inverts it; public entry point in the top layer;
    framework shells (controllers, models, jobs, migrations) carry no headings.
  - Enforcement is review. `stratum-lint` has no Ruby implementation; the
    grammar and semantics match its shared SL code table.
- **`foundations/config-as-data.mdc`** (007): new section "Formats outside
  Clojure". The rule is unchanged; a non-Clojure runtime uses its native data
  format (YAML in Rails) with the same data-only, schema-at-load and
  fallback-default requirements. Without it, 280's YAML config contradicted
  007's `.edn` wording.
- **`index.mdc`**: tree and languages table entries for 280 and 281.
- **`agents.md`**: quick-reference row, tree entry, Dewey range text.
- **`CLAUDE.md`**: quick-reference row, rules catalog entry, Dewey range entry.
- **`README.md`**: Ruby added to the languages range row.

## Testing Plan

Documentation-only change; no code paths. Checked by reading: frontmatter
matches the `meta/rule-format` schema (dewey, description, globs); the index,
`agents.md`, `CLAUDE.md` and the rule agree; each summary line and anti-pattern
row agrees with the body; each cross-referenced rule exists and says what the
reference claims.

The Ruby examples were traced by hand and **not executed**: they need Ruby 3.2
or later (`Data.define`) and no such interpreter was available where the rule
was written.

## Deployment Plan

Merges to `main`; consuming repos pick it up on their next submodule bump. No
existing consumer has Ruby sources, so no consumer changes behavior.

## Related Issues/PRs

No companion issue. The proposal and the choice of dewey 280 and 281 are
reviewed on this PR.

Two rules in one PR: 280's service example and structure section depend on
281's heading convention, so they are reviewed together. The diff is above the
~400-line guideline in CONTRIBUTING.md for that reason.

## Checklist

- [x] Rule follows `meta/rule-format` frontmatter schema
- [x] `index.mdc` updated (tree + table)
- [x] `agents.md` updated (quick reference + tree + range)
- [x] `CLAUDE.md` updated (quick reference + catalog + Dewey ranges)
- [x] Good and invalid examples included
- [ ] Ruby examples executed on Ruby 3.2+
