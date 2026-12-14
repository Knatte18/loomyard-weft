# Narrow a Rust hub's gate scope to the crates a change reaches

The `rust` language row named the `whole` scope kind, so on a Rust hub a computed, `--base` or `--card` call of
`lym gate test` ran each tier over the whole workspace.
This change adds the `rust-crates` scope kind and names it in the row.
Such a call now runs a tier over the workspace members a change touches and every member that depends on them.

## What changes

- **`internal/rustimpact`** (new) reads the workspace from `cargo metadata --format-version 1 --no-deps --offline`,
  run in the tier's `dir`.
  `--no-deps` lists the members with no registry read and no lock resolution.
  A member depends on another through a path dependency of any kind, dev and build dependencies included,
  or through a dependency that names it without a path, as one redirected by `[patch]` does.
  A member owns the files under its manifest's directory, and the deepest member wins.
  A package at the workspace root owns only its targets' source directories,
  and a target file beside its manifest, such as `build.rs`.
  A target's source file selects its member wherever it lies, along with the member whose directory holds it.
  `DeriveDiff` takes the diff from a base, `DeriveCards` the files a card names by path.
  Both drop tool output under `target` and inert paths, then return the owning members and their transitive dependents.
  A change of `Cargo.toml`, `Cargo.lock` or `rust-toolchain.toml` at the workspace root runs whole.
  So does a file no member owns, a card target that names no file, a base that is empty or no ancestor of `HEAD`,
  or a failed git read or `cargo metadata`.
  Each of those prints its reason.
- **`internal/gatecli`**: the `scopeKinds` registry maps `rust-crates` to `deriveRustScope` and `rustDiffShare`
  in the new `rustscope.go`.
  A narrowed share runs the tier once in its `dir`, with one `--package=<name>@<version>` word per crate as its
  `{targets}`.
  Because the kind derives a diff share, a key of scope `all` also narrows a `diff_only` tier and a low-risk
  `finalize` call.
- **`internal/langtable`**: the new `ScopeRustCrates` kind; in `languages.yaml` the `rust` row's `scope` becomes
  `rust-crates`.
  The preset's `tier0` becomes `cargo nextest run --locked {targets} {args}` with `all_targets: "--workspace"`,
  so a whole run still covers the workspace.
- **`internal/gateslot`**: a new reinterpretation, `gate-rust-scoper-narrows-to-crates`,
  registered in `internal/configreg`.
  On a hub under the `rust` scoper it flags each tier:
  one whose command takes targets now narrows, and one without them still runs whole, with the way to narrow it.
  It also flags risk paths and `diff_only` tiers, whose narrowing of scope-`all` keys now reaches the hub.
  It never rewrites the file.
  The config template's comments describe the narrowing.
- Docs: `docs/rust-hub.md`'s scoper, tier and gate-key sections, the scope row of `docs/languages.md`,
  the package tree and scoper sentence of `docs/overview.md`, and the `gatecli` package doc.

## Design decisions

- `--package=<name>@<version>` is one word per crate, because a tier's `{targets}` quotes each target as one shell word.
  `--workspace` moves from the command into `all_targets`, so a narrowed run passes the `--package` words without it.
- `--card` reads the cards by file path through the `planparser.CardSeeds` seeding for the row's `none` plan kind.
  Scoping by plan glyphs needs a Rust grammar in quarry, so the row still names no glyph alphabet.
- A root package's own directory holds the whole workspace.
  It therefore claims only its target directories, and any other root-level file, such as one under `.cargo`,
  runs whole.
- An existing Rust hub keeps its `--workspace` command with no `{targets}`, which still runs whole.
  The reinterpretation tells the operator about each such tier instead of rewriting a command the hub chose.
- `own_as_diff` stays true: the scope `own` runs as `diff`, since the own-only narrowing is the Go scoper's.

## Tests

- `internal/rustimpact/derive_test.go` (tier0) covers the ownership rules, nested members, the dependent closure,
  the tool-output and inert drops and the `--package` words over a hand-built `Workspace`.
  Of the whole fallbacks, the tests cover a root manifest or lock change and a file no member owns;
  none calls `DeriveCards`.
- `internal/rustimpact/workspace_test.go` (tier0) covers the parse of literal `cargo metadata` output.
- `internal/rustimpact/workspace_integration_test.go` (tier1) runs `DeriveDiff` with a real `cargo` over a git
  repository holding a workspace.
  It skips when `cargo` is not on PATH.
- `TestFlagRustCratesNarrowing` in `internal/gateslot` covers the reinterpretation.
- The `rust` row's gate facts in `langtable_test.go`, the preset's tier0 command in `configcli/preset_test.go` and
  the gate module's reinterpretation list in `configreg_test.go` are updated.

## Bounds

- The scope selects crates, not tests, so it never reports a change that selects no test.
- A crate that reads another crate's files by path, outside its dependencies, is missed.
  A key of scope `all` catches it only on a tier it runs whole,
  so not on a `diff_only` tier or in a low-risk `finalize` call.
- A module file beside a target source kept outside its member's directory goes to the member whose directory holds it.

## To check by hand

- **The real-`cargo` path has not run**: the machine the change was written on has no `cargo`,
  so run `internal/rustimpact`'s tier1 test on one that does.
- **`cargo nextest run` with `--package=<name>@<version>` has not run**, and no test passes that word to it.
  Run a narrowed tier on a Rust workspace; a refusal of the form would fail every narrowed run.
- **An ambiguous package selector fails the tier** (`internal/rustimpact/derive.go`):
  a member that shares both name and version with another package of the resolved graph makes cargo refuse
  `--package=<name>@<version>`, and the run does not fall back to whole.
- **The gate config template and the `rust` scoper** (`internal/gateslot/template.yaml`):
  the `scoper` and `diff_only` comments are both changed to drop the claim that it runs whole;
  confirm their wording.
- **A module directory named `target`** (`keptPaths` in `internal/rustimpact/derive.go`):
  it is dropped only at the worktree root and at the build root.
  Before `cargo` runs, the tier's `dir` stands in for the workspace root,
  so with a `dir` below the workspace root, a change confined to `<dir>/target/` selects nothing.
- **The way forward for a narrowed tier** (`FlagRustCratesNarrowing` in `internal/gateslot/reinterpret.go`):
  it says to put the `all_targets` value in place of the targets placeholder,
  which on the preset command keeps the run over the whole workspace;
  confirm that for a command of your own.

## Merge danger

**Door:** one-way
**Blast radius:** gate

The door is one-way because `hubreconcile` applies the new config reinterpretation to existing hubs.
It rewrites no file, and a reverted `rust` row still runs a command holding `{targets}` whole through `all_targets`.
