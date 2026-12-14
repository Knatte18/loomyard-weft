## Goal

```markdown
## Aim

Add Rust as a language lym runs, starting with a row that runs on this machine.
`docs/research/harness-gap-survey.md`, section "Which language to add first", sizes it and names its parts.

## Scope

- A row in `internal/langtable/languages.yaml` for `.rs`,
  with `Cargo.toml`, `Cargo.lock` and `rust-toolchain.toml` as build configuration and `target` as a tool path.
- The `whole` scope, `red_first: none`, `build_cache: none` and `extras: none`.
- A counter kind that reads `cargo-nextest`'s JUnit output through the JUnit reading the `pytest` and `vitest` counters share.
- A `rustfmt` formatter kind.
- A preset, a lens set under `internal/lenses/sets/` and a hub doc, as `docs/languages.md`'s "Adding a language" lists.

## Out of scope

- The farm: a rustup toolchain kind and a `cargo-lock` dependency kind come later, as their own task.
- Narrowing by `cargo metadata`.
- Plan glyphs: they wait on Rust grammars in quarry, which the quarry hub builds.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gate-template-misses-nextest-and-rust (class scope, severity MEDIUM, open in rounds 1)
  - rust-doc-omits-doctests-never-run (class design, severity MEDIUM, open in rounds 1)
  - rustfmt-single-root-edition (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
