```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each thing the diff changes, list everything that reads, calls, asserts or documents it, and report any member left wrong.

**Per change, the set found**

1. **The halt note's file shape** (`haltnote.Render`, `fenceFor`, `cutReason`, `Parse`). The fence is now variable-length and the reason can span lines.
   - The sole parser rule (`pattern/PATTERN-sole-parsers.md`, "The halt note: `internal/haltnote`") is covered: the parse stays in `haltnote`.
   - Reader `internal/reportengine/stops.go:138` `readHaltNotes` → `noteStop` → `failureClass(producer, note.Reason)` (stops.go:63-76) is covered. `strings.Fields` folds newlines, so the class matches the old one-line form.
   - Fixture writer `internal/reportengine/fake_test.go:449` builds notes with `haltnote.Render`, so it follows the new shape. Covered.
   - The legacy-note parse test (`haltnote_test.go:112`, three-backtick fence, one-line reason) still matches the old shape. Covered.
   - `haltnote/doc.go` and `docs/overview.md:1821-1822` are updated. `docs/overview.md:1861` makes no format claim. Covered.
   - `looparm.go:324` already wrote a multi-line reason (`cause + "\nstatus error: "…`), and the new parser reads it whole. Covered.

2. **The new `HaltReport` field** on `StepResult` (`run.go:128-131`) and `Result` (`shed.go:115-118`), and the new value passed as `haltNote.Reason`.
   - Producers: only the Halt/no-OnStuck blocked arm (`run.go:436`) and `Run`'s copy (`run.go:588`).
   - Other blocked arms leave it empty and fall back to `Reason`: the budget arm (`run.go:451`), the reroute cap (`reroute.go:75`) and the restore halt (`run.go:563`, `run.go:649`). Covered.
   - Consumers: `loomAfterStep` (`halt.go:176`) and `loomPostRun` (`arm.go:664`) are updated.
   - `ClassifyHalt` (`anomaly.go:115`) now receives the report. It tests only `HasPrefix(ReasonBounceBudgetExhausted)`, and the budget arm sets no report, so the class is unchanged. Covered.
   - `shedverbs/step.go:110` emits only `res.Reason`, which is still one line. Covered.
   - `shedengine/doc.go:72-73` is updated. Covered.

3. **The resolver choice** (`cwdResolver`, `verbReadsOnlyRunRecords`). Callers are `armServing` (`arm.go:218`) and `resolvePersistentPreRun` (`cli.go:304`), both changed. Covered.
   - Uncovered: the literal `"validate-description"` the new code adds at `arm.go:246` (finding 1 below).
   - Covered: `pattern/PATTERN-cwd-resolution.md:10` says only a verb that reads lym's records alone and takes no path calls `ResolveInside`. `validate-description` reads `_lym/landing/summary.md` and landing.yaml and takes no path, which I read as within the rule.
   - Covered: `docs/overview.md:93` and `docs/shared-libs/lymcwd.md:96-100` describe `ResolveInside` by its contract and name `output-paths` only as an example. Both stay true.
   - Covered: `loomcli/doc.go:214-215` and `docs/overview.md:1782-1783` are updated.
   - Covered: the `cli.go:285` comment covers output-paths' skip of arming. `validate-description` is still armed, so it needs no line there.
   - Covered: `outputpaths.go:65` calls `ResolveInside` directly and is unaffected.

4. **The wiring test** (`wiringfamily_pairhub_test.go`) builds its expected path from literals. That is an independent expected value, as the test rules ask. Covered.

5. **Commit trailers:** each commit has a `Root-Cause:` trailer. No `Pattern-Departure:` or `Loosened-Check:` trailer appears, and neither is needed. The task declares no PATTERN changes. Covered.

**Findings**

1. BLOCKING · consistency · `internal/loomcli/arm.go:246`
   The diff adds another copy of the verb-name literal `"validate-description"` in `verbReadsOnlyRunRecords`, beside the existing ones at `validate.go:104` (`Use:`) and `cli.go:380`. Its sibling in the same expression uses the named constant `shuttleengine.OutputPathsVerb`. PATTERN-code-conventions' Named constants rule says a name that can go stale is one named constant, "never a repeated literal". If the verb is renamed, `cwdResolver` silently falls back to the strict `lymcwd.Resolve`.
   - Evidence: `pattern/PATTERN-code-conventions.md` "Named constants"; grep hits at `validate.go:104`, `arm.go:246` and `cli.go:380`.
   - Fix: declare one constant for the verb name, use it at `validate.go:104`, `cli.go:380` and `arm.go:246`, and use it in the test too.

No throwaway repositories were created.

Tool calls:
1. Grepped for `ResolveInside`, any-directory wording and `validate-description` mentions in the docs, pattern files and stencils, to find the docs and rules naming the resolver choice. The manifest had only `lymcwd`'s code.
2. Read `PATTERN-cwd-resolution.md`, the `docs/overview.md` `lymcwd` contract, `docs/shared-libs/lymcwd.md` `ResolveInside` and the `cli.go` pre-run doc, plus a grep for halt-note docs. These are rule documents and docs describing the changed resolver and note, not yet read.
3. Grepped for halt-note docs, fence assumptions in `reportengine` and other consumers of a step result's `Reason`, to find any reader that assumes a one-line reason. The manifest lacked them.
4. Grepped for the `validate-description` literal and description-path constants, to check the named-constants rule. The manifest lacked every site of the literal.
