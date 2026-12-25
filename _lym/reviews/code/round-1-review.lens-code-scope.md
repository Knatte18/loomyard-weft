```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing every change in the diff to the board entry's goal points.

The decision record holds only `## Goal`. It has no `Added after Discussion` entries, so the decisions are the goal points below. No commit carries a `Pattern-Departure:` trailer.

**Decisions, and the changes that build each**

| # | Goal point | Built by |
|---|---|---|
| G1 | Level values become `off` and `on` in `stopclass`, the config key, cells, `run_settings`, and verb input and output | C1, C2, C3, C7 |
| G2 | Go names follow | C1 |
| G3 | Table columns, orch role, stencils, PATTERN entries, docs, help and messages | C4, C5 |
| G4 | Glossary, full and core, with the words not to use | C6 |
| G5 | "Full auto" only where the operator is away, and not stored | C6, plus one line in `docs/overview.md` |
| G6 | Old stored values read as the same mode, the reconcile rewrites them, and a deploy never turns auto off or on | C7, C8, C9; one gap, see finding 1 |
| G7 | An old `@off` cell stays dead, and the change description says how the two are told apart | C10, C11; `_lym/landing/summary.md`, "Telling old and new `@off` cells apart" |
| G8 | `on` and `off` read as text, with a test | C12 |
| G9 | What each mode does, the two buttons, and `docs/research` and `docs/benchmarks` stay | Holds: every row in `stopclass/actions.go` keeps its verdicts, the bar changes only its level words, and the stat lists no file in the two directories |

**Changes, and the decision each traces to**

| # | Change | Traces to |
|---|---|---|
| C1 | Constants and values renamed in `stopclass`, `beamsetting`, `dobbyengine`, `hubgeom`, `beamcli`; row fields become `atOff` and `atOn` | G1, G2 |
| C2 | Bar words, conditions and click argument in `reedengine` and `reedcli`; re-recorded `tmuxrec/testdata` | G1; the recordings are forced |
| C3 | Verb input, help and messages: `boardcli/triagestart.go`, `beamcli/autonomytable.go`, `loomcli/decisioncmd.go`, `beammodes.go` | G1, G3 |
| C4 | README, overview, hub-view, GUI spec, orch role, stencils, PATTERN entries, doc comments | G3 |
| C5 | GUI drawings lose their old third segment, `off` | Forced by G3: the renamed `halts` segment would otherwise stand beside a second `off` |
| C6 | Both glossaries | G4, G5 |
| C7 | `RenamedLevel`, `checkTaskSetting`, `ReadStampedLevel`, `autonomyLevelNamed`, and `triageagent/record.go` adopting the stamped level | G6 |
| C8 | New off/on reinterpretations of the hub's `beam.yaml` and profiles, `CarryAutonomyLevels` (the prime's local file included), `renamedValues` | G6 |
| C9 | The two-levels reinterpretations only flag now; the unattended functions and constants are renamed, with their IDs kept | G6, forced: rewriting `off` to the level now called `off` would be empty |
| C10 | Cell marker, `currentCellName`, `planCellFold`, `markCellNames` and its walk commit; `removedAutonomyLevels` deleted | G7 |
| C11 | `admitCellWrite` and `ReconcileCellNames`, which split `refuseTaskStrandCellWrite`; the matching text in `configcli/doc.go` and `PATTERN-config-layers.md` | Forced by G7: an `@off` cell set in an unmarked file would be dropped as an old one |
| C12 | Quoted template value; bare and quoted rows in `dobbyengine/config_test.go:200-203` | G8 |
| C13 | Reworded notices in `driftengine/askparentcarry.go` and `loomengine/reinterpret.go` | Forced by G1 and G3 |
| C14 | `slices.Sorted(maps.Keys(...))` in the two cell loops of `autonomycells.go` | Forced: both loops were rewritten for C10 |

No change is without a decision, so there is no unrequested scope.

**Findings**

1. **LOW, class `scope`**, `internal/dobbyengine/autonomyfold.go`, `ReinterpretAutonomyOffOn`.
   - **Summary:** "A deploy never turns auto off or on in a hub" is not met for a hub shared by machines on different builds. The first upgraded machine rewrites the hub's stored `full` to `on`. A machine still on the older build then refuses `on` and acts as at `halts`, so auto turns off there until it is updated.
   - **Evidence:** `_lym/landing/summary.md`, "Mixed versions": "An older build on another machine refuses `off` and `on` as levels, and acts as at `halts` while it cannot read one." The old refusal shows on the removed side of the diff of `internal/dobbyengine/config_test.go`, whose accepted rows were only `halts` and `full`. The goal names "hubs on other machines" in the same bullet.
   - **Weight:** An already shipped build cannot be changed, and the goal also asks the reconcile to rewrite the value, so the two demands pull against each other. The description's only advice is to update every machine before setting `@off` cells. It does not tell the operator that auto stops on the machines not yet updated.

**Tool calls (5 of 6)**
1. The decision record and `git diff --stat`: my context held only a summary of the goal and no file list.
2. Non-test diff, first part: the pieces were read before the context was compacted, so the hunks were gone.
3. Non-test diff, second part: same reason.
4. Non-test diff, third part: same reason.
5. `_lym/landing/summary.md`, four test diffs and a grep for `on`/`off` rows: needed to settle G7's description and G8's test, and only summarized in my context.

I created no throwaway repository.
