```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's Goal points.

**Decisions.** The record has no `Added after Discussion` entries and no `## Rulings` content.
- **G1:** a `languages.yaml` row for `.rs`, with `Cargo.toml`, `Cargo.lock` and `rust-toolchain.toml` as build configuration and `target` as a tool path.
- **G2:** the `whole` scope, `red_first: none`, `build_cache: none` and `extras: none`.
- **G3:** a counter kind that reads cargo-nextest's JUnit output through the shared JUnit reading.
- **G4:** a `rustfmt` formatter kind.
- **G5:** a preset, a lens set under `internal/lenses/sets/` and a hub doc, as `docs/languages.md` "Adding a language" lists.
- **Out of scope:** the farm (toolchain and dependency kinds), narrowing by `cargo metadata`, and plan glyphs.

**Per change → decision**
- **C1, the `rust` row in `internal/langtable/languages.yaml`:** builds G1 and G2. Its `plan.formatter: rustfmt` builds G4 and its `preset` builds G5. `shell_guard_extensions: [.rs]` is forced, since every row states its files facts.
- **C2, the nextest counter kind:** builds G3. It covers `CounterNextest` in `counters.go`, `nextest.go` built on `junitCounterKind`, the `counterKinds` entry, the `prepareResults` hook in `counterkinds.go` and `invocationresults.go`, and the `countersdoc.go` and `junitcounter.go` headers.
  - The hook and `ResultsFileStaysLocal` with its reworded field comment are forced by G3: the JUnit path can only be set in a config file, and the farm is out of scope.
- **C3, the rustfmt formatter kind:** builds G4. It covers `FormatterRustfmt` and its kind name in `langtable.go`, `rustfmt.go`, the `formatters` entry in `format.go`, and the `sourceformat/doc.go` bullet.
  - The `rustfmt.go` exemption in `literalscan_enforcement_test.go` is forced by `PATTERN-language-table` (the `Cargo.toml` literal).
- **C4, `internal/lenses/sets/rust.yaml`:** builds G5. The added `rust` layer check in `lenses/config_test.go` is forced by it.
- **C5, the docs:** `docs/rust-hub.md` builds G5. The README link and the `docs/languages.md` preset and kinds-table edits are forced, since the docs they update would otherwise be stale.
- **C6, the `TestApplyPreset` rust row in `preset_test.go`:** forced by G5, since "Adding a language" step 7 names that test.
- **C7, three rewritten test cases:** forced by C1 and C3, because "rust" and "rustfmt" are now declared.
  - The preset refusal case moves from `rust` to `zig` and its message now lists rust.
  - `PlanRow("rust")` becomes `PlanRow("zig")`.
  - `AnUndeclaredFormatterKind` moves from `rustfmt` to `clang-format`.
- **C8, the `langtable_test.go` rows for the new row's gate, files, plan, session and farm facts:** forced by C1.
- **C9, the `harness-gap-survey.md` preamble and its `docs/research/README.md` index entry:** forced by `PATTERN-research-preamble`, since a change that acts on a study updates both.
- **C10, the new gatecli tests:** forced by C2. These are the `nextest` constant, the nextest subtest in `scopekind_test.go`, the `TestResultsArgsRefusal` rows in `trx_test.go`, and `TestNextestJUnitContract`.
- **C11, `TestManifestEdition`:** forced by C3.

**Per decision → changes**
- **G1:** C1 and C8.
- **G2:** C1 and C8.
- **G3:** C2 and C10.
- **G4:** C1 (`plan.formatter`), C3 and C11.
- **G5:** C1 (preset), C4, C5 and C6. The hub doc covers the scoper, the build step, the tiers, red-first and the farm, which step 6 asks for.
- **Out of scope respected:** the row has no farm block, the nextest tier is kept off the farm, there is no plan glyph alphabet, and nothing reads `cargo metadata`.

**Findings:** none. Every change traces to a Goal point or is forced by one, and every Goal point has a change that builds it.

Tool calls: none. No throwaway repository was created.
