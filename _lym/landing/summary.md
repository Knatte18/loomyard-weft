# Narrow a Rust hub's gate scope to the crates a change reaches

The `rust` language row named the `whole` scope kind, so on a Rust hub every computed, `--base` or `--card` call of `lym gate test` ran each tier over the whole workspace.
This change adds the `rust-crates` scope kind and names it in the row.
A call now runs a tier over the workspace members a change touches and every member that depends on them.

## What changes

- **`internal/rustimpact`** (new) reads the workspace from `cargo metadata --format-version 1 --no-deps --offline`, run in the tier's `dir`.
  `--no-deps` lists the members with no registry read and no lock resolution.
  A member depends on another through a path dependency of any kind, dev and build dependencies included.
  A member owns the files under its manifest's directory, and the deepest member wins.
  A package at the workspace root owns only its targets' source directories, and a target file beside its manifest, such as `build.rs`.
  `DeriveDiff` takes the diff from a base, `DeriveCards` the files a card names by path.
  Both drop tool output under `target` and inert paths, then return the owning members and their transitive dependents.
  A change of `Cargo.toml`, `Cargo.lock` or `rust-toolchain.toml` at the workspace root runs whole.
  So does a file no member owns, a card target that names no file, or a `cargo metadata` that fails.
  Each of those prints its reason.
- **`internal/gatecli`**: the `scopeKinds` registry maps `rust-crates` to `deriveRustScope` and `rustDiffShare` in the new `rustscope.go`.
  A narrowed share runs the tier once in its `dir`, with one `--package=<name>` word per crate as its `{targets}`.
  Because the kind derives a diff share, a key of scope `all` also narrows a `diff_only` tier and a low-risk `finalize` call.
- **`internal/langtable`**: the new `ScopeRustCrates` kind; in `languages.yaml` the `rust` row's `scope` becomes `rust-crates`.
  The preset's `tier0` becomes `cargo nextest run --locked {targets} {args}` with `all_targets: "--workspace"`, so a whole run still covers the workspace.
- **`internal/gateslot`**: a new reinterpretation, `gate-rust-scoper-narrows-to-crates`, registered in `internal/configreg`.
  On a hub under a scoper of this kind it flags each tier:
  one whose command takes targets now narrows, and one without them still runs whole, with the way to narrow it.
  It also flags risk paths and `diff_only` tiers, whose narrowing of scope-`all` keys now reaches the hub.
  It never rewrites the file.
- Docs: `docs/rust-hub.md`'s scoper, tier and gate-key sections, the scope row of `docs/languages.md`,
  the package tree and scoper sentence of `docs/overview.md`, and the `gatecli` package doc.

## Design decisions

- `--package=<name>` is one word per crate, because a tier's `{targets}` quotes each target as one shell word.
  `--workspace` moves from the command into `all_targets`, so a narrowed run passes the `--package` words without it.
- `--card` reads the cards by file path through the existing `planparser.CardSeeds` seeding for the row's `none` plan kind.
  Scoping by plan glyphs needs a Rust grammar in quarry, so the row still names no glyph alphabet.
- A root package's own directory holds the whole workspace.
  It therefore claims only its target directories, and any other root-level file, such as one under `.cargo`, runs whole.
- An existing Rust hub keeps its old `--workspace` command with no `{targets}`, which still runs whole.
  The reinterpretation tells the operator about each such tier instead of rewriting a command the hub chose.
- `own_as_diff` stays true: the scope `own` runs as `diff`, since the own-only narrowing is the Go scoper's.

## Tests

- `internal/rustimpact/derive_test.go` (tier0) covers the ownership rules, nested members and the dependent closure over a hand-built `Workspace`.
  It also covers the whole fallbacks, the tool-output and inert drops, and the `--package` words.
- `internal/rustimpact/workspace_integration_test.go` (tier1) runs `DeriveDiff` with a real `cargo` over a git repository holding a workspace.
  The workspace has a root package, a dependency, a dev-dependency and a root file outside every target.
  This pins the parse of cargo's own output.
  It skips when `cargo` is not on PATH, and this machine has none, so it has not run here.
- `internal/gateslot/reinterpret_test.go` adds `TestFlagRustCratesNarrowing`.
- The kind registry test covers the new kind's entry.
  The `rust` row's gate facts in `langtable_test.go` and the preset's tier0 command in `configcli/preset_test.go` are updated.

## Bounds

- The scope selects crates, not tests, so a change never reports that it selected no test.
- A crate that reads another crate's files by path, outside its dependencies, is missed; the keys of scope `all` catch it.
- `--package=<name>` selects by name, so a workspace member that shares its name with a dependency from another source makes cargo refuse the selection as ambiguous.

## Merge danger

**Door:** one-way
**Blast radius:** gate
