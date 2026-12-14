# Add a Rust language row that runs on this machine

lym can now run a Rust hub: a Cargo workspace or package, built from its `Cargo.lock` and tested with cargo-nextest.
`docs/research/harness-gap-survey.md` names Rust as the first language to add.

What the change adds:

- A `rust` row for `.rs` in `internal/langtable/languages.yaml`,
  with the `whole` scope and no red-first, build cache or extras.
- A `nextest` counter kind that reads cargo-nextest's JUnit file through the reader `pytest` and `vitest` use.
- A `rustfmt` formatter kind.
- `lym config preset rust`, the lens set `internal/lenses/sets/rust.yaml` and `docs/rust-hub.md`.

Left for later: the farm (a rustup toolchain kind and a `cargo-lock` dependency kind), narrowing by `cargo metadata`,
and plan glyphs, which wait on Rust grammars in quarry.

## Design decisions

- **The gate declares its own nextest profile.**
  cargo-nextest has no command-line option for the JUnit path.
  Before each invocation the gate writes a tool config file declaring the profile `lym-gate`,
  and adds `--tool-config-file` and `--profile` to `{args}`.
  Settings of the repository's default profile are inherited; those of another profile, such as `ci`, are not.
  A call's own `--profile`, `-P` or `--tool-config-file` is refused.
- **A `nextest` tier never goes to the farm**, on any hub, since no farm run reads that config file.
  The message naming why a results-file tier stays local is reworded to cover this.
- **`rustfmt` runs once per crate edition.**
  Run on files alone it parses them as 2015, so each file takes the edition of its nearest `Cargo.toml`,
  including one inherited through `edition.workspace = true`.
- **The format step puts back unasked rewrites, for every language.**
  rustfmt also rewrites the child modules a file declares.
  `internal/sourceformat/step.go` now restores from HEAD any dirty source file that was not asked for,
  and adds a note only when a file stays changed.
  The source extensions of languages with a formatter decide what counts, so other dirty files are left alone.
  A source file that something else edits while the step runs is restored too.

## To check by hand

`cargo`, `cargo-nextest` and `rustfmt` were not available, so no real Rust tool has run against this change.
`TestNextestJUnitContract` skips without cargo and cargo-nextest.

- On a machine with the tools, run `TestNextestJUnitContract`,
  then apply the preset to a real Cargo workspace and run its build step and `tier0`.
- Check that an empty test selection ends with exit code 4 and reads as a pass with zero tests; no test runs that case.
- Run the format step on a branch that changes a file declaring `mod x;`,
  and check that the unchanged child module is left as HEAD holds it.
- Template coverage of nextest and Rust: the diff adds the `nextest` counter, its results rule
  and the `rust` scoper to `internal/gateslot/template.yaml`; read that new wording.
- Doctests never run: cargo-nextest runs none and the build step compiles none.
  `docs/rust-hub.md`, section "Tiers", states this; check that the bound is acceptable.
- rustfmt edition in a workspace: the grouping by edition in `internal/sourceformat/rustfmt.go` is unit-tested,
  for a virtual workspace and for a member whose edition differs from the root package's.
  Check with a real `rustfmt` that such a workspace formats under the editions passed.

## Merge danger

**Door:** two-way
**Blast radius:** sourceformat
