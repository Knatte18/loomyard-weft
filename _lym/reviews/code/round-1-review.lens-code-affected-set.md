```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I checked what reads or describes it and whether the diff left that reader correct.

**Change → affected set → covered or not**

1. **`runBuild` reruns a crashed build once.** It now writes a second build record, sets `rerun` and `runner_crash` on build records, and adds a stderr line.
   - `internal/gatecli/doc.go` crash-rerun section: covered.
   - `pattern/PATTERN-gate-slot.md` shared-build entry: covered.
   - `report.go` `runReport`: the `rerun` map leaves out `Build`, and `buildRuns` and `buildSeconds` count each record. Correct as left.
   - `detachwait.go` `callHost` and `ranEveryListedTier`: both skip `Build`. Correct.
   - `gateslot/chooser.go` `newRunHistory`: skips `Build`. Correct.
   - `closing.go` `unjudgedRuns`: blocked tiers carry no `crash`, so a build that crashes twice closes as a judged failure. That is the existing behaviour for a failed build; correctness is another lens's call.
   - `gateslot/runlog.go` doc comments on the `RunnerCrash` and `Rerun` fields: **not covered** (F1).
   - `docs/dotnet-hub.md:68`, which describes the build as running once per call: **not covered** (F3).
   - `docs/overview.md:1224` says "runs once per call": still true as a general statement.
   - `TestRunBuild`: covered.
2. **The build's exit code now goes through `gaterun.TierExitCode` instead of `exitCodeOf`.**
   - Readers of `buildExit`: `budget.go:288`, `farmroute.go:657`, and `build.go` `reportBlocked`, which passes it on as the call's exit code. All take the code as it is.
   - Exit-code consumers in `verifytree`, `loomshed`, `landingshed` and `gatefixer`: a search for special handling of 1 against other codes found none.
   - The doc comment on `TierExitCode` still says "a finished tier command": **not covered**, minor (F2).
3. **The new `rerun-loaded` notice kind and the `host_busy_share` field.**
   - `gateslot/budgetrecord.go` const and field docs: covered.
   - `noticeLine` in `budget.go`: covered.
   - `run.go` `budgetUnconfirmed` and the `runEnd` field doc: covered.
   - `report.go` reads `BudgetNotices` only for `droppable`: unaffected.
   - `PATTERN-test-speed.md`: covered.
   - Package doc (`doc.go` budget section): covered.
   - `TestBudgetJudgment`: covered.
   - No stencil, spec or doc outside `internal/gateslot` and `internal/gatecli` names the notice kinds (search under `docs/`, `pattern/` and stencils).
4. **New `testRequest.hostLoad` field and `probeHostLoad`.** Both production constructors are wired: `cli.go` and `rungate.go` `RunGate`. Test requests that leave it nil read 0, as the field doc says.
5. **PATTERN declarations.** The directive declares no PATTERN changes, so nothing to check. The `PATTERN.md` one-line entries for gate-slot and test-speed still hold after the change.
6. **Commit messages.** Neither commit has a `Pattern-Departure:` or `Loosened-Check:` trailer. Each has a `Root-Cause:` trailer naming the defect its diff removes. In `TestRunBuild` the old timeout assertion became `blocked == tt.wantOK`, which is no looser on the timeout rows.

**Findings**

- **F1. LOW, consistency.** `internal/gateslot/runlog.go:137-139` and `:150-154`. The `RunnerCrash` doc says it "ended a tier run with no failing test", and the `Rerun` doc says it is "set on the record of a tier's one rerun". After this diff, `build.go` (`buildCrash`, `rerunCrashedBuild`) also sets both fields on build records, so a reader of the record format is told they appear only on tier records. Fix: extend both docs to name the shared build's records.
- **F2. LOW, consistency.** `internal/gaterun/attempt.go:189-192`. The `TierExitCode` doc says "a finished tier command … so a test runner that died of one reads as a runner crash". The diff's `build.go:136` now uses it for the build command as well, so the comment describes a narrower contract than its callers rely on. Fix: name any gate command, the build included, in the doc.
- **F3. LOW, consistency.** `docs/dotnet-hub.md:68`. The dotnet hub doc says lym runs `gate.build` once per call on this machine. It does not say that a crashed build, such as the CLR crash with exit 134 that started this goal, now runs once more. That user-facing description of `shared_build` is left incomplete. Fix: add a clause saying a build that exits 128 plus a crash signal runs once more after the rerun delay.

**Tool calls**

1. grep across `docs/`, `pattern/` and `internal` for build-rerun wording and the notice kinds, plus the `gateslot/runlog.go` field docs and the `gateslot` doc. My context lacked the readers outside `gatecli` and the field doc text.
2. grep of `docs/overview.md` and the exit-code consumers, plus a read of `docs/dotnet-hub.md:62-72`. My context lacked the doc wording and any special handling of exit 1.

I created no throwaway repositories.
