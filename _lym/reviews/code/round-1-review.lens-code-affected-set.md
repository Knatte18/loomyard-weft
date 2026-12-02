```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the affected set found, covered or not**

- **Row constant `NameWebster` → `NameWeave` and the recipe row and edges.**
  - Covered: the Go callers in `loomcli`, `driftengine`, `loomshed`, `loomrecipe`, `reportengine` and `battencli`; the recipe YAML and its testdata; specs, the board skill, the overview doc and the sandbox suite.
  - Not covered:
    - `internal/driftengine/doc.go:283` (finding 2).
    - `docs/loomyard-overview.svg:101` (finding 4).
    - The refusal text in `internal/loomcli/decision.go:1598` (finding 5).
  - Not stale: test fixtures that use `"Webster"` as an arbitrary row name in `battenshed`, `landingshed`, `arbiterstop`, `boardengine` and `dobbyengine`. Each tests behaviour that does not depend on the row's name.
  - Implementer mentions are correctly left alone: `fabriccli/merge_verbs.go:54`, the `shedrecipe` `websterEntry` labels, and the `Webster's begin-batch/dispatch` lines in the specs and stencils.
- **The three-field board status (`RunStatusShowing`, `RunStatusProducer` taking the second field).**
  - Covered: every Go reader goes through `RunStatusProducer`/`IsRunStatus`: `dobbyreads.planned`, `orchcli.ownLandingHold`, `peers.recipeRow`, `raddlewiring`, `pawlwiring`, `runsettings`, `RunHolds`, `ProjectRecordHeld` and `boardserve/write.go:190`.
  - Display only: `render.go:1083` `atCell` shows `Weave · Weaver`, which is the intended display.
  - Not covered:
    - The viewer page's own parser, `board.html:281-283` (finding 1).
    - Docs and package docs that define the status form (finding 3).
  - `role-beams.md:125` is still correct, since its test is "no run status".
- **Timing phase table: `Weave` and the legacy `Webster` row both map to the implementer phase.** Covered for tapestry, which inherits jacquard's families, and asserted by the new timing row.
- **`Implementer.Title`, `pairImplementer` and the overview child stage.** Covered: the `fixerTimeout` caller is refactored, and `overviewEntryNumber` still gets the bare producer.
- **Commit messages.** There is no `Pattern-Departure` trailer. The `Root-Cause` trailer is present on the display commit. Nothing to flag here.
- **Declared PATTERN changes.** None are declared, so there is nothing to check.

**Findings**

1. **MEDIUM, design.**
   - Location: `internal/boardengine/board.html:281`
   - Summary: the viewer page's `isRunStatus` accepts exactly two ` · ` parts. An entry at the implementer row now reads `running · Weave · Weaver`, so the page treats it as not run-held and offers **Release** (line 573) on an entry a run holds. The server then refuses it (`boardserve/write.go:194-196`).
   - Evidence: `board.html:282-283` (`parts.length === 2`), `board.html:573`.
   - Fix: make the page match `RunStatusProducer`: at least two parts, with non-empty first and second parts.
2. **LOW, consistency.**
   - Location: `internal/driftengine/doc.go:283`
   - Summary: the package doc still gives the fix route as `--to Webster`. `fixRoute` now returns `Weave` (`verify.go`, `weaveRow`).
   - Evidence: `doc.go:281-283`.
3. **LOW, consistency.**
   - Location: `internal/boardengine/doc.go:215`
   - Summary: the run-lock doc still defines the run-status form as `"&lt;state&gt; · &lt;producer&gt;"`, composed by RunStatus. The diff adds a third, display-only field that `RunStatusShowing` composes and `IsRunStatus` accepts.
   - The same two-field description also stands at `internal/loomcli/doc.go:36` ("Each status transition writes `&lt;FSM state&gt; · &lt;producer&gt;`") and `docs/overview.md:1519`. Both now describe the loom write incompletely.
   - Evidence: `boardengine/doc.go:215-216`, `loomcli/doc.go:36`, `docs/overview.md:1519`.
4. **NIT, consistency.**
   - Location: `docs/loomyard-overview.svg:101`
   - Summary: the overview diagram's pipeline box between Plan and Parent-Align still labels the row `Webster`.
   - Evidence: `loomyard-overview.svg:100-102`.
5. **LOW, consistency.**
   - Location: `internal/loomcli/decision.go:1598`
   - Summary: the reworded refusal says "each fresh implementer prompt" but then "every Webster session spawned later" and "whose notice reaches Webster inline". At the Weave row, Weaver's strands are affected too (`docs/overview.md:1316`), so naming one implementer is now wrong.
   - Evidence: diff piece 011, `decision.go` hunk at line 1595.

**Tool calls**

1. Grepped the run-status form wording and remaining row mentions. My context lacked the docs that define the status form.
2. Read `docs/overview.md:1515-1523`, `loomcli/doc.go:33-40`, `role-beams.md:120-128`, and grepped for board.html tests. My context lacked those definition sites.

I created no throwaway repositories.
