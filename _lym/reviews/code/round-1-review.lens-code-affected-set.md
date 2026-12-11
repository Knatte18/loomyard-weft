```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: what outside the diff reads or asserts what the diff changes.

**Per change, the set I found:**
- **Recipe YAMLs** (arras, tapestry, darn, hardener, sampler): `Finalize` is now the terminal, with an empty `on_done`.
  - `shedbuild/loomcontract.go:174` (`checkFinalizeEndsInTerminals`) still passes: the path past Finalize is empty. Covered.
  - The `shedbuild` parse rule that terminals is non-empty still holds. Covered.
  - `shedcheckkit.Check` call in `shape_test.go:270`: updated. Covered.
  - The testdata fixture `tapestry-rows-before-motif.yaml`: updated. Covered.
  - The header comments of every recipe: no `Friction-Reflect` is left under `contracts/`. Covered.
- **Deleted `loomshed.NameFrictionReflect`, `NewFrictionReflect` and its `InterruptPolicies` entry:** a repo-wide grep finds no Go reference left. Covered.
- **Deleted shedrecipe `"FrictionReflect"` registry row and `frictionReflectEntry`:**
  - `registry.go` and its `TestNames`: updated.
  - The conformance and simple-entry tables: updated.
  - The `entries_simple.go` file header: updated.
  - No pattern/ background file lists the engine. Covered.
- **Resume behaviour:** a status naming `Friction-Reflect` that is not done now hits the unknown-row hard error at `shedengine/run.go:244-251`. A done one short-circuits at `run.go:229-230`.
  - Generic tests still cover both paths: `TestStep_AlreadyDone` and `TestStep_DoneWithEmptyOnDone`.
  - No loomcli, shedverbs or batten code keys on the row name (grep). Covered.
- **reportengine timing tables:** the string survives as `legacyFrictionReflectRow`, so tests that replay old histories keep their meaning (`timing_test.go:311-369,403,989-1014`). Covered; one NIT below.
- **Docs:**
  - `docs/overview.md` (frictionengine line, halt paragraph), `docs/loomyard-overview.svg`, loomcli `cli.go` long help and `doc.go`: updated. Covered.
  - `docs/benchmarks/test-redundancy.md:1519-1522,1573-1574,2652` names the deleted `TestFrictionReflect_*` tests. It is a measurement report, so the stale-figure rule exempts it. Not a finding.
  - `docs/research/*` studies name the row as recorded data. None of them recommends dropping it, so no preamble update is due (PATTERN-research-preamble). Not a finding.
- **Stencils and specs** tracked in this repo: none names the row. Covered.
- **PATTERN.md and pattern/:** no entry or background file describes the row (only the unrelated `PATTERN-lym-files.md:34`). No PATTERN changes are declared, so none are owed.
- **Commit messages:** neither commit carries a `Pattern-Departure:` trailer. None is needed, since no PATTERN entry forbids what the goal asks for. The timing-map departure is the code-scope lens's to judge.
- **`tools/tokencount/count_test.go:475`:** it uses the string as historical row data and asserts no current recipe. Not forced.

**Findings:**
1. **NIT**, consistency, `internal/reportengine/timing_test.go:1014`
   - The failure message hard-codes "Friction-Reflect row" while the rest of the test names the row through `legacyFrictionReflectRow`. If the constant changes, the message goes stale. Format the constant into it instead.
   - Evidence: `timing_test.go:1014` against `timingspans.go:51`.

No other member of the affected set is left wrong.

**Tool calls:**
1. Grepped the tracked spec, stencil and `_lym` files, `PATTERN.md`, `pattern/` and the research index for the row name. The manifest's grep left out `_lym`, and no pattern/ background file had been read.
2. Read the `docs/research` studies naming the row: each one's status and outcome, and any line about dropping the row. This was to check whether PATTERN-research-preamble requires a preamble update.

I created no throwaway repositories.
