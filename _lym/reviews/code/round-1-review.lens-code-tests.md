```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, I name the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. Re-run once per visit, then hand back the second transient halt in that visit: `TestGoDriver_LandingRerun`, row "a transient halt at full is re-run once…" (`internal/sheddriver/landingrerun_test.go`).
2. A driver restarted after a re-run grants no second one in the same visit: `TestGoDriver_LandingRerun`, row "a driver restarted after the re-run…", which seeds `earlierRerun`.
3. The third halt at the row still reaches the operator after re-runs: `TestGoDriver_LandingRerun`, rows "a later visit…" and "a goto onto the row starts a new visit" (`wantSettle: VerdictOperator`, `wantHalts: 3`).
4. A kind that is not transient (spent fixer) is handed back at once: `TestGoDriver_LandingRerun`, row "a spent fixer's halt…".
5. No re-run at `halts`: `TestGoDriver_LandingRerun`, row "a transient halt at halts…".
6. A gate result maps to its kind, and only budget-only and memory pressure are transient (a mixed failure set is no kind): `TestGateHaltKind` (`internal/landingshed/handback_test.go`).
7. Every Parent-Align fixer halt names a kind, and an escalate the arbiter judges first names none: `requireHalt` and `requireEscalateHalt` (`internal/landingshed/parentalign_fixer_test.go:66-101`). Finalize's halt sites have no such assertion, but a missing kind there only means the halt is handed back as before, so this is not critical.
8. The re-run is a `lym-settle` event with actor `lym`: `TestSettlementEventDraft`, row `LandingRerun` (`internal/loomengine/arbiter_test.go`).
9. The engine writes `halt_kind` on a Halt Stuck's blocked status and every other status write clears it, so a restarted driver reads the kind: **none**. The driver test hands the driver a ready-made status (`landingStatus`), so neither the `persistHalt` write nor the clearing writes run in any test.

**Findings**

- **MEDIUM · design · `internal/shedengine/run.go:419-427`, `:977`; `goto.go:159`, `:302`; `failedstop.go:91`.** No test pins that the engine writes `HaltKind` to the blocked status and clears it on every other write.
  - If the write breaks, every landing halt reads as having no kind and D5's re-run stops happening, with no test failing.
  - If the clearing breaks, a later status carries a stale kind.
  - The sibling field `Refusal` is pinned for exactly this, written and cleared, in `internal/shedengine/refusal_test.go:82-126`. Rows there, a Halt Stuck with a kind persisted and then a resume, goto or failed write clearing it, would hold this.
  - A grep of `_test.go` files under `internal/` finds `HaltKind`/`halt_kind` only in `sheddriver/landingrerun_test.go`, `landingshed/parentalign_fixer_test.go` and `landingshed/handback_test.go`, and none under `shedengine`.
- **NIT · consistency · `internal/landingshed/handback_test.go:453-455` (the diff's `TestGateHaltKind`).** The `TransientHalt(HaltFixerSpent)` check sits after the table loop as a one-off assertion. It belongs as a row in the table, or in a small table of kinds and their transient verdicts.

No narrow-test redundancy found. `TestGoDriver_LandingRerun` is itself one broad table test. It overlaps the shape of `TestGoDriver_BoundedRowsSettleOnceThenHandBack` (`internal/sheddriver/lymsettle_test.go:60`), but its rows for level, visit and restart don't fit that test's two-stop rows.

Tool calls:
1. Grep for `HaltKind`/`halt_kind` across test files, plus `Refusal` in shedengine tests and the D4 driver test names, to find whether any test pins persistence. My context held no test files outside the diff.
2. Read `lymsettle_test.go` 50-110 and grep for hard-cap tests, to judge whether the new driver test could be a row of an existing broad test.

No throwaway repositories created.
