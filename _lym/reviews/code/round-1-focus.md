---
round: 1
focus:
  - "internal/rustimpact (workspace.go, derive.go): does member ownership plus the path-dependency closure reach every crate a change can affect under real `cargo metadata --no-deps` output? Settle virtual workspaces, root-package claims, targets whose source lies outside the manifest directory, members nested under another claim, renamed or deleted files and removed members, and a tier `dir` that is a workspace subdirectory or a second workspace."
  - "internal/rustimpact/derive.go, the drop and fallback order: for each file outside crate sources that cargo, rustc or nextest reads (manifests, lock, toolchain file, .cargo config at root or below, .config/nextest.toml), does the change run whole, narrow or run nothing, and is that correct and as docs/rust-hub.md and internal/rustimpact/doc.go say?"
  - "The narrowed tier command `cargo nextest run --locked {targets} {args}`: what does it do when the reached crates hold no test, when a `--package` name is ambiguous with a dependency of the same name, or when `{args}` carries a filter, and does the gate judge each result correctly?"
  - "internal/gatecli/rustscope.go and scopekind.go: compare with the other scope kinds and every reader of the scope kind or scoper. Settle card scope (cards naming files or crates not yet created, seeds with no file, tiers in different dirs), --base and green-base handling, the empty share, diff_only and risk-ranked finalize, and whether what gatecli/doc.go says about --guards, guard and vet steps holds."
  - "internal/gatecli coverage: is the changed wiring (rust scoper call to rendered tier command) exercised by any test, or only the derivation in internal/rustimpact? Weigh this against the repository's test conventions."
  - "internal/gateslot/reinterpret.go FlagRustCratesNarrowing: is each flagged line true and its way forward workable for every tier and risk setting a rust hub can hold, and does its reuse of FlagDiffOnlyNarrowing duplicate or misstate anything an earlier reinterpretation already reports?"
  - "docs/rust-hub.md, docs/languages.md, docs/overview.md, the package and file comments and the three commit messages: does each behaviour claim match the code, and does any other document or comment still describe the rust row as running whole?"
---

Seed for round 1.
The decision record asks for a new scope kind named in the `rust` row, a preset tier command that takes targets, and an update to `docs/rust-hub.md`.
Glyph-based scoping is outside this task.
