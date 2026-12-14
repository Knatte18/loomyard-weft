```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not**

1. **`CounterNextest` / `counterKindNames` "nextest"**
   - `counterKinds` registry: covered.
   - Kind-registry test: covered.
   - `countersdoc.go`: covered.
   - `docs/languages.md` kinds table: covered.
   - Results-args refusal table: covered.
   - Tier validation `checkTierCounter` builds its kind list from `CounterKinds()`: covered.
   - **NOT covered:** `internal/gateslot/template.yaml:16` still lists the counter as "(go-json, vstest, pytest or vitest)".
   - **NOT covered:** `template.yaml:21-22` has a per-counter results rule for pytest and vitest but none for nextest. That rule would be: the gate puts `--tool-config-file=lym:&lt;config&gt; --profile=lym-gate` at the front of `{args}`, and a call may not hold `--profile`, `-P` or `--tool-config-file`.
2. **`ResultsFileStaysLocal` widened meaning** ("cannot write or send back")
   - Comment in `counters.go`: covered.
   - **NOT covered:** `internal/farmcore/placement.go:32` (`BarResultsFile`) and `:73` (`RunFacts.ResultsFileStaysLocal`) still say only "the farm would keep" or "does not send back".
   - **NOT covered:** the printed cause at `internal/gatecli/farmroute.go:208`, "asks for a results file, which the farm would keep", misstates why a nextest tier stays here.
3. **New row `rust` / `gate.scoper: rust`**
   - langtable tests: covered.
   - Preset test: covered.
   - `docs/languages.md` preset section: covered.
   - README: covered.
   - **NOT covered:** `internal/gateslot/template.yaml:55` still says "The hub's language row, one of go, dotnet, python, typescript and none", and describes each row's scoping without rust.
4. **`FormatterRustfmt` / `formatterKindNames` "rustfmt"**
   - `formatters` registry: covered.
   - `sourceformat/doc.go`, including the "from PATH" sentence: covered.
   - `docs/languages.md` formatter row: covered.
   - Literal exemption entry: covered.
   - Undeclared-formatter refusal test rewritten to `clang-format`: covered, and it still checks what its name says.
5. **`prepareResults` field and `startInvocationResults` failure path**
   - Field comment: covered.
   - `startInvocationResults` doc: covered.
   - Only one caller, `tierrun.go:799`: covered.
   - The farm path (`farmattempt.go:328`) calls `resultsWords` without `prepareResults`. It is unreachable for nextest because `BarResultsFile` fires first, so there is no finding.
6. **Lens set `rust`**
   - `sets/rust.yaml`: covered.
   - `config_test` layer list: covered.
   - `lenses/template.yaml:15` names no list of sets: nothing to change.
7. **Research preamble and index (PATTERN-research-preamble)**
   - Report preamble outcome and index entry updated together, status kept `open`, and the index outcome opens with "open": covered.
8. **Declared PATTERN changes:** none declared in the directive, so nothing to check.
9. **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. The two rewritten refusal rows, "rust"→"zig" and "rustfmt"→"clang-format", are reworded inputs, not loosened checks.

**Findings**

1. **MEDIUM, design.** Location: `internal/gateslot/template.yaml:16`, `:21-22` and `:55`. The gate config template still lists only the old counter kinds and rows: it omits the `nextest` counter, its results rule (the words the gate owns), and `rust` as a scoper row. An operator reading the template never learns that a `rust` scoper or a `nextest` counter exists, or which words a nextest call may not pass. This is one recurring enumeration gap. Evidence: `template.yaml:16` "counter (go-json, vstest, pytest or vitest)", `:21-22` pytest and vitest rules only, `:55` "one of go, dotnet, python, typescript and none".
2. **LOW, consistency.** Location: `internal/gatecli/farmroute.go:208`, with `internal/farmcore/placement.go:32` and `:73`. The `ResultsFileStaysLocal` comment in `counters.go` was widened to "cannot write or send back", but the farm bar's comments and its printed cause still say "which the farm would keep". For a nextest tier, the cause line misstates why the run stays local: no farm run could read the tool config file. Evidence: `farmroute.go:208` `tierKeyName(tier, tierResultsLeaf) + " asks for a results file, which the farm would keep"`, `placement.go:32` "a results file of a kind the farm would keep", `placement.go:73` "a results file the farm does not send back".

**Tool calls**
- A grep across `docs`, `internal`, `cmd`, `contracts` and `plugins` for enumerations of counter kinds, formatter kinds, lens sets and PATH programs. The manifest had covered only the gate template and `docs/languages.md`.
- A read of the `BarResultsFile` comments in `internal/farmcore/placement.go` and its printed cause in `internal/gatecli/farmroute.go`, to check the widened `ResultsFileStaysLocal` meaning against the code that prints it. The manifest showed only `RunBar`'s switch.

I created no throwaway repository.
