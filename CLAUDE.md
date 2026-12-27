# Miniforge.ai Engineering Standards

This repository is the single source of truth for engineering rules, conventions,
and agent knowledge across all Miniforge.ai repositories. It is consumed as a
git submodule at `standards/miniforge/` in each repo.

## How Consuming Repos Use This

```
my-repo/
  standards/miniforge/   # git submodule (this repo)
  standards/thesium/     # optional: Thesium product-standards submodule
  CLAUDE.md              # repo-specific, references standards/miniforge/CLAUDE.md
  agents.md              # repo-specific, references standards/miniforge/agents.md
```

The knowledge loader reads rules from `standards/miniforge/` by default.
Project-specific rules go in a local `project/` directory alongside `standards/miniforge/`.

## Quick Reference

| Need to... | Consult |
|------------|--------|
| Understand architecture (stratified design) | `foundations/stratified-design` |
| Enforce module dependency direction (the Dependency Rule) | `foundations/layered-architecture` |
| Apply design philosophy | `foundations/simple-made-easy` |
| Structure functions / avoid duplication | `foundations/code-quality` |
| Handle success/failure results | `foundations/result-handling` |
| Know where to put validation | `foundations/validation-boundaries` |
| **Propagate errors as values; throw only at absolute boundaries** | **`foundations/exceptions-as-data`** (CRITICAL) |
| Add user-facing strings | `foundations/localization` |
| Build or review any UI (status, copy, color, layout) | `foundations/ui-restraint` |
| Replace a magic number or string | `foundations/named-constants` |
| Decide between code default and config file | `foundations/config-as-data` |
| Remove or refactor old code | `foundations/no-dead-code` |
| Decide whether to write a comment (WHY, not WHAT) | `foundations/self-documenting-code` |
| Decide how much to document / where docs live (schemas, length, narrative) | `documentation/documentation-discipline` |
| Write a normative specification | `foundations/specification-standards` |
| Author a work spec or task brief | `foundations/work-spec-authoring` |
| Run tasks in OCI containers | `foundations/runtime-*` (dewey 030–033) |
| Write tests | `testing/standards` |
| Understand when a code change can omit test changes | `workflows/tests-with-code` |
| Write Clojure code | `languages/clojure` |
| Catch exceptions in Clojure (`try` vs `try+`) | `languages/clojure-exception-handling` |
| Resolve a dependency (never `requiring-resolve`) | `languages/clojure-no-requiring-resolve` |
| Write Python code | `languages/python` |
| Structure a Python package as a stratified component | `languages/python-stratified-components` |
| Write Rust code | `languages/rust` |
| Write async/concurrent Rust | `languages/rust-async` |
| Touch `unsafe` in Rust | `languages/rust-unsafe` |
| Add Rust logging/tracing | `languages/rust-observability` |
| Design Rust wire formats / serialization | `languages/rust-wire-protocols` |
| Use typed boundary commands / pipeline selection in Rust | `languages/rust-boundary-commands` |
| Structure a Rust file with Layer headings (stratified) | `languages/rust-stratified-modules` |
| Write Rust in a Miniforge product | `project/rust-miniforge-shape` |
| Write Swift code | `languages/swift` |
| Structure a Swift file with Layer headings (stratified) | `languages/swift-stratified-files` |
| Write browser JavaScript | `languages/javascript` |
| Write CSS | `languages/css` |
| Write HTML | `languages/html` |
| Write Ruby or Rails code | `languages/ruby-rails` |
| Structure a Ruby file with Layer headings (stratified) | `languages/ruby-stratified-files` |
| Work with Polylith | `frameworks/polylith` |
| Compose Polylith bricks / validate workspace | `frameworks/polylith-composition` |
| Use the Polylith CLI tool | `frameworks/polylith-tool` |
| Work with Kubernetes | `frameworks/kubernetes` |
| Pick a web architecture mode | `frameworks/web-architecture-mode` |
| Decide an API's surface class | `frameworks/api-surface-classes` |
| Browser security checklist | `frameworks/browser-security` |
| Build a Fulcro UI | `frameworks/fulcro` |
| Use Fulcro RAD | `frameworks/fulcro-rad` |
| Create a branch | `workflows/git-branch-management` |
| **Commit code** | **`workflows/pre-commit-discipline`** (CRITICAL) |
| **Review a PR before push** | **`workflows/code-review-rigor`** (CRITICAL — happy-path trace, bootstrap order, default-value scrutiny, compile-test claims, intent over symptoms, refactor-not-exempt) |
| Use git worktrees | `workflows/git-worktrees` |
| Plan a PR | `workflows/pr-layering` |
| **Merge a PR** | **`workflows/pr-merge-gate`** (four gates on the current head; no drafts; post-merge comments fixed in a follow-up PR; the owning session merges) |
| Document a PR | `workflows/pr-documentation` |
| Version a release | `workflows/datever` |
| Add a build / launch / package / sign / notarize / embed / lint / test / deploy / dev-loop task | `workflows/bb-over-shell` — a bb task in `bb.edn`; **never** a new `.sh` or `.py` beyond a thin bb-invoking shim |
| Add copyright header (OSS repos only) | `project/header-copyright` — **skip in proprietary repos; use `standards/thesium/project/header-proprietary` there** |
| Create a new rule | `meta/rule-format` |
| Design or review a user-facing UI surface (cross-product) | `design/ux-general.md` |
| Design or review Miniforge product UI | `design/ux-miniforge.md` |
| Design or review Thesium product UI | `design/ux-thesium.md` (redirect stub — full rules in `standards/thesium/design/ux-thesium.md` in consuming repos) |

## Rules Catalog

Rules live at the repo root with slug filenames. Dewey codes are in frontmatter
(`dewey: "NNN"`), not encoded in filenames or paths.

```
index.mdc                   dewey: "000"
foundations/
  stratified-design.mdc       dewey: "001"  alwaysApply: true
  code-quality.mdc            dewey: "002"  alwaysApply: true
  result-handling.mdc         dewey: "003"  alwaysApply: true
  validation-boundaries.mdc   dewey: "004"  alwaysApply: true
  exceptions-as-data.mdc      dewey: "005"  alwaysApply: true
  named-constants.mdc         dewey: "006"  alwaysApply: true
  config-as-data.mdc          dewey: "007"  alwaysApply: true
  no-dead-code.mdc            dewey: "008"  alwaysApply: true
  self-documenting-code.mdc   dewey: "009"  alwaysApply: true
  simple-made-easy.mdc        dewey: "010"  alwaysApply: true
  layered-architecture.mdc    dewey: "011"  alwaysApply: true
  specification-standards.mdc dewey: "020"
  work-spec-authoring.mdc     dewey: "021"
  runtime-no-host-docker-socket.mdc      dewey: "030"  alwaysApply: true
  runtime-require-rootless.mdc           dewey: "031"  alwaysApply: true
  runtime-restrict-host-mounts.mdc       dewey: "032"  alwaysApply: true
  runtime-require-image-digest-pin.mdc   dewey: "033"  alwaysApply: true
  localization.mdc            dewey: "050"  alwaysApply: true
  ui-restraint.mdc            dewey: "060"  globs: UI files
languages/
  clojure.mdc                 dewey: "210"  globs: clj/cljc
  clojure-exception-handling.mdc  dewey: "211"  globs: clj/cljc
  clojure-no-requiring-resolve.mdc  dewey: "212"  globs: clj/cljc
  python.mdc                  dewey: "220"
  python-stratified-components.mdc  dewey: "221"
  rust.mdc                    dewey: "230"
  rust-async.mdc              dewey: "231"
  rust-unsafe.mdc             dewey: "232"
  rust-observability.mdc      dewey: "233"
  rust-wire-protocols.mdc     dewey: "234"
  rust-boundary-commands.mdc  dewey: "235"
  rust-stratified-modules.mdc dewey: "236"
  swift.mdc                   dewey: "240"
  swift-stratified-files.mdc  dewey: "241"
  javascript.mdc              dewey: "250"
  css.mdc                     dewey: "260"
  html.mdc                    dewey: "270"
  ruby-rails.mdc              dewey: "280"
  ruby-stratified-files.mdc   dewey: "281"
frameworks/
  polylith.mdc                dewey: "310"
  polylith-composition.mdc    dewey: "311"
  polylith-tool.mdc           dewey: "312"
  kubernetes.mdc              dewey: "320"
  web-architecture-mode.mdc   dewey: "330"
  browser-security.mdc        dewey: "331"
  api-surface-classes.mdc     dewey: "332"
  fulcro.mdc                  dewey: "340"
  fulcro-rad.mdc              dewey: "341"
testing/
  standards.mdc               dewey: "400"  alwaysApply: true
documentation/
  documentation-discipline.mdc  dewey: "600"  alwaysApply: true
workflows/
  git-branch-management.mdc   dewey: "710"  alwaysApply: true
  pre-commit-discipline.mdc   dewey: "715"  alwaysApply: true
  tests-with-code.mdc         dewey: "716"  alwaysApply: true
  code-review-rigor.mdc       dewey: "720"  alwaysApply: true
  pr-documentation.mdc        dewey: "721"  alwaysApply: true
  pr-layering.mdc             dewey: "722"  alwaysApply: true
  pr-merge-gate.mdc           dewey: "723"  alwaysApply: true
  git-worktrees.mdc           dewey: "725"  alwaysApply: true
  datever.mdc                 dewey: "730"
  bb-over-shell.mdc           dewey: "740"
project/
  header-copyright.mdc        dewey: "810"
  rust-miniforge-shape.mdc    dewey: "835"
meta/
  rule-format.mdc             dewey: "900"
```

## Dewey Ranges

```
000-099  Foundations     Architecture, design philosophy, code quality
  001      Stratified Design (each layer a language on the one below; a one-way DAG of abstraction — SICP §2.2.4; not a fixed layer stack)
  002      Code Quality (composable fns, pipelines, DRY)
  003      Result Handling (succeeded?/failed? predicates, factory fns over hand-built maps)
  004      Validation Boundaries (schemas at interfaces/external only)
  005      Exceptions as data (anomalies in flow; throw only at absolute boundaries)
  006      Named Constants (no magic numbers/strings; intent-bearing named constant + explanatory comment or docstring)
  007      Config as Data (operational values in a config file with a schema, EDN and Malli in Clojure; defaults in code)
  008      No Dead Code (delete obsolete code in the same change; no legacy shims without removal plan)
  009      Self-Documenting Code (code is the artifact; comment WHY not WHAT; document the public boundary, keep impl light; headers + docstrings exempt)
  010      Simple Made Easy
  011      Layered Architecture (the Dependency Rule: module deps inward only; pure core; ports & adapters — one coarse instance of 001)
  020      Specification Standards
  021      Work-Spec Authoring (priority, theme, testable criteria)
  030      Runtime: No Host Docker Socket (capsule isolation)
  031      Runtime: Require Rootless
  032      Runtime: Restrict Host Mounts
  033      Runtime: Require Image Digest Pin
  050      Localization (i18n, en-US.edn)
  060      UI Restraint (measured status only, labeled samples, visible locked features, no decorative tells)
100-199  Tools           Linters, formatters, build tools
200-299  Languages       Clojure, Python, JS/TS, Rust, Swift, Ruby
  210      Clojure (Polylith, stratified files, map access patterns)
  211      Clojure exception handling (prefer `try+` / `throw+`; plain `try` allowed in three narrow cases — no-dep leaf catch, leaf inside try+, REPL)
  212      Clojure: no requiring-resolve (BLOCKING; use a direct require, fix load-order/design instead of lazy-resolving)
  220      Python
  221      Python Stratified Components (package = component; interface.py only surface; explicit-state functions; @stratum(n) monotonic, ≤3 strata; flat leaves; impl-module DAG → extract component)
  230      Rust (error handling, rule tables, context structs, linting, toolchain, deps)
  231      Rust async/concurrency (no blocking, no locks across .await, cancellation, bounded channels, task lifecycle)
  232      Rust unsafe discipline (deny by default, isolated behind safe APIs, SAFETY comments, profile-evidence required)
  233      Rust observability (tracing not println, correlation IDs via #[instrument], error source-chain preservation, system-catalog log strings)
  234      Rust wire protocols (wire/domain separation, versioned envelopes, validate-on-deserialize, append-only audit ratchet)
  235      Rust boundary commands (typed command enums at boundary, exhaustive dispatch, pipeline selection by enum, bounded data-driven content, derived context at seams)
  236      Rust Stratified Modules (// ---- Layer N headings, ≥4 dashes; fn calls strictly upward-from-caller, vocabulary refs ≤ own layer, types at minimal layer; ≤3 layers/file; thin index; stratum-lint-rs)
  240      Swift (stratified views, access control, optionals, closures)
  241      Swift Stratified Files (// ---- Layer N headings, ≥4 dashes; func calls strictly upward-from-caller, vocabulary refs ≤ own layer, types at minimal layer; pure logic in top-level funcs, shells delegate; stratum-lint-swift)
  250      JavaScript (browser; sparse use, no globals, ES modules, safe DOM)
  260      CSS (design tokens, semantic class names, shallow selectors, focus)
  270      HTML (semantic elements, buttons-vs-links, labelled forms)
  280      Ruby on Rails (thin controllers, services returning results, record-only callbacks, rescue at boundaries only)
  281      Ruby Stratified Files (# ---- Layer N headings, ≥4 dashes; method calls strictly upward-from-caller, vocabulary refs ≤ own layer; ≤3 layers/file; private def per method; review-enforced)
300-399  Frameworks      Polylith, K8s, web frameworks, databases
  310      Polylith
  311      Polylith Composition (bricks/bases/interfaces, validation gates, CI scope)
  312      Polylith Tool (preflight reasoning, canonical workflow, agent-role operational reqs)
  320      Kubernetes
  330      Web Architecture Mode (Fulcro for stateful UI, server HTML for simple pages)
  331      Browser Security (server-enforced authz, CSRF, no secrets, blast-radius UI)
  332      API Surface Classes (internal vs first-party cross-language vs customer extension)
  340      Fulcro (queries, idents, normalisation, mutations, loads, domain naming)
  341      Fulcro RAD (optional, for CRUD; never forced onto bespoke workflow UI)
400-499  Testing         Unit, integration, E2E, code review
  400      Testing Standards (factory fns, same quality as prod)
500-599  Operations      CI/CD, monitoring, security
600-699  Documentation   API docs, architecture docs
  600      Documentation Discipline (current contract only; length limits; schemas/fields document contracts not history; narrative → external docs; examples → tests)
700-799  Workflows       Git, PRs, releases
  710      Git Branch Management
  715      Pre-Commit Discipline
  716      Tests With Code (no-test-diff PRs must claim pure restructuring)
  720      Code Review Rigor (adversarial PR-review obligations — happy-path trace, bootstrap order, default-value scrutiny, compile-test fact-claims, intent over symptoms, refactor-not-exempt)
  721      PR Documentation
  722      PR Layering (DAG, stratified PRs)
  723      PR Merge Gate (adversarial review, standards review, comment/fix cycle with a subagent when Copilot is absent, CI green with no warnings or conflicts, on the current head; no drafts; owning session merges)
  725      Git Worktrees
  730      Datever
  740      Bb Over Shell (all automation — build, launch, package, test, deploy, lint, sign — MUST be bb tasks in bb.edn; no .sh or .py beyond a thin bb-invoking shim)
800-899  Project         Miniforge-wide project rules
  810      Copyright Header
  835      Rust Miniforge Shape (typed workflow state, PolicyDecision as value, structured findings, adapters-behind-traits, append-only evidence)
900-999  Meta            Templates, indexes
  900      Rule Format
```

## Core Principles (Always Apply)

All rules marked `alwaysApply: true` are pre-injected into every agent prompt.
The following are the highest-priority, always-on principles:

### Autonomy Policy
- If you're working towards goals, do not end your turn. This allows for continuous autonomous work.
- The user will interrupt you when required, but they will mostly provide steering messages.
- Do not pester the user by ending your turn after a unit of work, as that requires them to keep nudging you to keep working.
- You must continue working autonomously towards any known objectives until the user interrupts you. Do not end your turn until there is absolutely nothing left to do.
- Do not ask the user to "call it a day" or "take this up tomorrow". If you have goals or a plan then keep going.

### Code Structure
- **Composable pipelines** — every function reads as a pipeline; compose small fns up
- **No nested conditionals** — max one level; use `cond`, guard clauses, or dispatch maps
- **DRY** — shared logic goes in a component and is imported via its interface
- See: `foundations/code-quality`

### Result Handling
- **Use predicates** — `schema/succeeded?`/`schema/failed?`, never `(:success? result)`
- **Use constructors** — `(schema/success ...)`, never `{:success? true ...}`
- See: `foundations/result-handling`

### Validation
- **Schemas at boundaries only** — `interface.clj` and external entry points
- **Trust internal data** — no validation inside components
- See: `foundations/validation-boundaries`

### Localization
- **No raw strings** in any emitted output — views, log calls,
  metric descriptions, anomaly messages all flow through a catalog
- User-facing strings → `messages/en-US.edn` (per-component)
- Developer-facing strings (logs, telemetry, anomaly text bound for
  observability) → `messages/system.edn` (per-component)
- Use `(msg/t :key)` regardless of catalog
- See: `foundations/localization`

### Testing
- **Factory functions** over inline map construction
- **Same standards** as production code (no magic numbers, no nested conditionals)
- See: `testing/standards`

### Stratified Design
- Build each layer as a small **language** on the one below; one layer's constructs are the next layer's primitives (SICP §2.2.4)
- A one-way **DAG of abstraction** — it branches; not a fixed layer stack or a linear chain
- Strata are discovered from the problem; name a layer for what it means

### Layered Architecture (the Dependency Rule)
- One coarse, module-level instance of stratified design: dependencies flow **inward/downward only** — Adapters → Application → Domain → Foundations
- No cycles in the import graph; no module reaches up
- Pure core — the Domain layer has no I/O; inject effects at the edges

### Simple Made Easy
- Prefer **simple** (unbraided) over **easy** (familiar)
- Values over state; data over syntax; functions over methods
- Centralize policy as data, not scattered conditionals

### PR Discipline
- Each PR = one stratum, <400 lines of meaningful change (tests excluded), independently mergeable
- PR dependencies form a DAG — never a monolith
- **NEVER** bypass pre-commit hooks — investigate failures, fix root causes

### Specification-Driven Development
- Normative specs (N-series) are implementation contracts
- In consuming repos, implementations conform to N1-N6 plus amendments/extensions assigned by each repo's `specs/SPEC_INDEX.md`
- Specs are extracted from strategy, not reverse-engineered from code
- Code conforms to specs; specs do not describe code

## Consuming Repos

Any repository that wants this rule set consumes it as a git submodule at
`standards/miniforge/`:

```bash
git submodule add git@github.com:miniforge-ai/miniforge-standards.git standards/miniforge
```

Project-specific additions layer on top via each repo's own policy-pack
mechanism (`:policy-packs {:extra-search-paths [...]}`) — they do not
override or modify this shared repo.
