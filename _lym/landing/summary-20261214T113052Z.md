# Add a Rust language row that runs on this machine

Adds Rust to the language table as a row whose gate runs locally:
a `rust` row in `internal/langtable/languages.yaml`, a `nextest` counter kind, a `rustfmt` formatter kind,
a preset, a `rust` lens set and `docs/rust-hub.md`.
The farm, narrowing by `cargo metadata` and plan glyphs are left for later work.

## The row

- `.rs` sources, also guarded against shell writes.
  `Cargo.toml`, `Cargo.lock` and `rust-toolchain.toml` are build configuration, and `target` is a tool path.
- Gate: the `whole` scope with `own_as_diff: true`, as the `none` row has, plus `red_first: none`, `build_cache: none` and `extras: none`.
- Plan group: only `formatter: rustfmt`.
  It names no glyph alphabet, because quarry parses no Rust.
  It names no test-file patterns, because a Rust unit test sits in the source file it tests.
  The fixer cap therefore reads every path of a Rust plan as a test file, which errs toward over-covering.
- No farm block, so the row's tier runs stay on this machine.
- Preset: the build step is `cargo test --workspace --locked --no-run`.
  `tier0` is `cargo nextest run --workspace --locked {args}` with `counter: nextest` and `results: junit`.
  It also sets the usual webster `diff` scope, inert paths, `refuse_raw: [cargo test, cargo nextest]` and `lens_set: rust`.
  It sets no `language.skills`, because the scribe plugin ships no Rust skills.

## The nextest counter kind

cargo-nextest has no command-line option or environment variable for the JUnit file's path.
The path can only be set as a profile's `junit.path` in a config file.
So the counter kind gets a new optional `prepareResults` hook on `counterKind`, which `startInvocationResults` calls once the results path is known.
For nextest, the hook writes `nextest-tool.toml` beside the gate's JUnit file.
That file declares the profile `lym-gate`, with the JUnit file's absolute path as its `junit.path`.
The results words are `--tool-config-file=lym:<config> --profile=lym-gate`.

- The profile inherits the repository's default profile.
  cargo-nextest joins `junit.path` onto its store directory, and an absolute path replaces that directory.
- If the tool config can't be written, the gate logs it and runs the invocation with no results words, as it does when it can't make the results directory.
  The tier then fails for want of a results file.
- The gate owns `--profile`, `-P` and `--tool-config-file`, so a call that passes any of them is refused, as other kinds' results options are.
- The JUnit reader is the same one the `pytest` and `vitest` kinds use.
  Exit code 4 (no tests selected) counts as a pass when the file holds no test.
  Exit codes 94, 96, 101 and 104 are named in the run's messages.
- The declaration sets `ResultsFileStaysLocal`, so a `nextest` tier stays off the farm on any hub.
  No farm run could read a config file written on the calling machine.
  That field's comment now says "cannot write or send back" to cover this case.

## The rustfmt formatter kind

It runs `rustfmt` from PATH.
Run on bare files, rustfmt parses them as the 2015 edition, so the kind passes `--edition`.
The edition comes from the first `edition = "…"` line of the worktree's root `Cargo.toml`, whether in `[package]` or `[workspace.package]`.
If the manifest names no edition, the choice is left to rustfmt and the repository's `rustfmt.toml`.
`internal/sourceformat/rustfmt.go` holds the `Cargo.toml` literal and is added to the language-literal exemptions.

## Docs

- `docs/rust-hub.md` covers the scoper, the build step, the tier, red-first, formatting, gate keys, raw-run refusal, the lens set, plans and the farm.
- `docs/languages.md`'s kinds table and preset section are updated.
- The README links the new hub doc.
- The gate counters documentation and `internal/sourceformat`'s package doc describe the new kinds.
- The harness gap survey's preamble and index entry record that the Rust row landed.
  The study stays `open`, because its ranked gaps and Rust's farm and narrowing are still to do.

## Tests

- The shipped-table tests pin the new row's gate, files, plan, session and farm facts.
- `TestApplyPreset` writes the rust preset and checks its build, tier and lens set.
- The invocation-results test checks the nextest words and the written tool config.
- The results-args refusal table gains the nextest rows.
- The lens-set test checks for the `rust` layer.
- `TestManifestEdition` covers the edition read.
- `TestNextestJUnitContract` (tier1) runs a real cargo-nextest with the gate's words over a crate with one passing and one failing test.
  It checks exit code 100 and the counts read from the file cargo-nextest wrote.
  This machine has no `cargo`, `cargo-nextest` or `rustfmt`, so that test skips here.
  The tool-config approach and the absolute `junit.path` rest on cargo-nextest's documentation and source.
  They have not been run against a live cargo-nextest yet.

## Merge danger

**Door:** two-way
**Blast radius:** gate
