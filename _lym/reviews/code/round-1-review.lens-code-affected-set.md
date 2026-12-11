```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list everything that reads or describes it and whether the diff covers it.

**Affected set per change**
- **Markers changed to `darn-guards parent-align finalize`** (26 guards in `cmd/lym`, plus the new marker on `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck`):
  - `pattern/PATTERN-test-speed.md`, the Gate keys table and the "Slow checks carry `//lym:only`" bullets: NOT covered.
  - `cmd/lym/crosscompile_test.go:27` doc comment: NOT covered.
  - `PartitionOnlyTests` in `internal/gatecore/marked.go:75`, which holds back marked tests at every key the marker does not name: affects the two newly marked tests, NOT covered.
  - The hub's `gate.gates.darn-guards` declaration: covered.
  - The template comment: covered.
  - No other `//lym:only parent-align finalize` marker in `cmd/lym` was missed.
- **`RowFixer.Guards`/`GuardsNote` and `guarded`** (`internal/gatefixer`):
  - Package doc and the `WrapRowGate` doc: covered.
  - `TestWrapRowGate`: covered.
  - The `PATTERN-gate-slot` "Gate fixer" rule (one fixer per failed evaluation): partly at odds.
  - The `gatefix-body-darn` stencil: NOT adjusted for guard reports.
- **`spawnFixer` split out of `spawnAndJudgeAgain`**: its only callers are inside `rowgate.go`. Covered.
- **`guards` element key, `GateFixerRequest.GuardsKey`/`Guards`, `resolveGuardsGate`** (`internal/shedrecipe`):
  - Package doc, file header, `TestGateFixerElement`, `darn-recipe.yaml`: covered.
  - `GateFixerSetting` in `internal/loomrecipe/recipekeys.go` reads only `fixer`: unaffected.
  - The verify-site list in the `PATTERN-gate-slot` background (new `<row> guards gate` site through `verifytree.Verify`): NOT covered.
- **`Env.GuardCommand`**:
  - `wiring.go:954` sets it: covered.
  - The Env built in `landingdeps.go` has no DarnWrite row: unaffected.
  - `envkit.go:470` and `fixture_test.go:278` lack the seam. They break only when a darn row is built with a non-nil `GateFixer`, which the gate tests decide. Not flagged.
- **`guardCallSource` and `guardsNoteFormat`** (`internal/loomcli`): the only consumer is `gateFixerSeam`. Covered, except the note's clash with the darn fixer stencil.
- **One added line in `wiring.go`**: the file-length ratchet entry at `cmd/lym/filelength_test.go:46` is NOT covered.
- **Commit messages**: none carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. No declared PATTERN changes, so there is nothing to check landed.

**Findings**

1. **BLOCKING, design.** `internal/loomcli/wiring.go:954`
   - The diff adds one line, so `wiring.go` is 1664 lines, past its ratchet entry of 1663. This breaks `PATTERN-file-length`, which says a listed file may only shrink.
   - Evidence: `cmd/lym/filelength_test.go:46` holds `"internal/loomcli/wiring.go": 1663`, and `git show <base>:internal/loomcli/wiring.go | wc -l` gives 1663. The handler's `lym gate test --gate darn-guards` run fails `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` with "internal/loomcli/wiring.go: 1664 lines, past its ratchet entry of 1663".

2. **BLOCKING, consistency.** `pattern/PATTERN-test-speed.md:57-68` and `:172-173`
   - The background the `PATTERN-test-speed` entry points to ("markers per the background") is not updated for the new key.
   - Lines 172-173 say: "A whole-repository guard of `cmd/lym`, one that carries no `//lym:watch`, names `parent-align finalize`. So do the tree-sitter link check and the Linux cross-compile." Every one of them now names `darn-guards parent-align finalize`.
   - The Gate keys table (lines 57-68) has no `darn-guards` row with its site (Darn-Write's guard pass) and scope `marked`.
   - The diff now marks `TestOverview_RealFilePassesCheck`, a whole-repository check in `internal/pattern`, with `//lym:only`, which no marker bullet admits.

3. **BLOCKING, design.** `cmd/lym/clitree_test.go:321` and `internal/pattern/overview_test.go:15`
   - Before the diff, these two tests carried no marker. Now `PartitionOnlyTests` (`internal/gatecore/marked.go:75`) holds them back at every key other than `darn-guards`, `parent-align` and `finalize`.
   - So `card`, `batch`, `webster`, `webster-fix`, `darn-write`, `code-burler-fix`, `harden-*`, `pr-review` and `adopt` no longer run them, even when their package changes.
   - Example: a Code-Burler-Fix change that breaks the CLI form now first fails at Finalize. The amended entry says the change "narrows nothing", and the summary says "nothing is narrowed".

4. **MEDIUM, consistency.** `pattern/PATTERN-gate-slot.md:108-109` and `:119-125`
   - The background lists every site that runs `verifytree.Verify`, including the Darn-Write red-first gate as its own site.
   - The new Darn-Write guard pass is not added, though it is a new `Verify` site under the verify hold with its own call and its own record entries. It is built through `loomshed.NewVerifyGate` with label `<row> guards gate` (`internal/shedrecipe/entries_gatefixer.go:187`).

5. **MEDIUM, design.** `contracts/stencils/gatefix/gatefix-body-darn.md` against `internal/loomcli/gatefixer.go:625-626` (`guardsNoteFormat`)
   - The stencil is not changed. It still opens "The darn writer's gate failed at the end of its turn" and tells the fixer to run `{{.fix_gate}}`, which is the `darn-write` call.
   - The report note added in Go says to run the guard call "wherever this prompt says to run the gate call". So a report file overrides a prompt rule the stencil states, and the guard fixer never runs the `darn-write` call.
   - A regression the guard fix makes in the diff's own packages then reaches the writer: the entry fails again over the fixer's tree (`rowgate.go` `guarded`, `waitThenRun(store, rec, inner, ...)`).
   - Either the stencil gains wording for a guard-pass report, or the note keeps both calls.

6. **MEDIUM, consistency.** `internal/gatefixer/rowgate.go`, `guarded` loop (`for err == nil && result.Passed { ... spawnFixer ... waitThenRun ... }`)
   - One evaluation of the entry's `Gate` can spawn several fixers, up to attempts plus one: guards fail, a fixer runs, the entry passes, the guards fail again, another fixer runs.
   - The `PATTERN-gate-slot` "Gate fixer" rule (`pattern/PATTERN-gate-slot.md:181`) reads "only `gatefixer`, one fixer per failed evaluation".
   - Each fixer follows its own failed guard evaluation, so this may be within the rule's intent. But the loop's several fixers per entry evaluation differ from `spawning`'s one, and neither the background nor the rule is updated to say so.

7. **LOW, consistency.** `cmd/lym/crosscompile_test.go:27`
   - The doc comment still reads "Only the parent-align and finalize gate keys run it, and a call of theirs over the whole tree always does." The marker two lines below now also names `darn-guards`.

Tool calls:
1. grep for `upkeep` and gate-fixer mentions in `internal/gateslot/doc.go`, `internal/gatecli/doc.go`, `pattern/`, `docs/` and `loomrecipe`: to find which rule documents describe gate keys and the fixer, which the manifest did not cover.
2. Read `pattern/PATTERN-gate-slot.md:100-125` and `:179-230`, plus the `fixer` lines in `loomrecipe/recipekeys.go` and `docs/overview.md`: to check the verify-site list and the gate-fixer rule against the new site.
3. Read `pattern/PATTERN-gate-slot.md:183-215` and grep `PATTERN.md` for fixer entries: to read the gate-fixer rule's full text.

I created no throwaway repositories.
