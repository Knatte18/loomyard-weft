```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** a refused build in a budget re-run turns void after the build, so a later `SharedBuild` tier runs without it. Idea bullet 1 asks to confirm this with a test, then keep `buildDone` unset on a refused build or report the later tier blocked.
- **G2:** two hubs with different `gate.farm.slots` replace each other's farm server. Idea bullet 2 asks for one server per farm machine whose count does not flip, with `pair` output saying which value holds.

**Changes and what they trace to:**
- **C1** `internal/gatecli/build.go`: `e.buildDone = true` moves below the two refusal returns (start refusal and memory-cap start refusal), and the doc comment changes with it. Traces to G1, the "keep `buildDone` unset" branch. A memory-cap refusal at start is also a refused build, so it is inside G1.
- **C2** `internal/gatecli/run.go:532`, the `buildDone` field comment: forced by C1.
- **C3** `internal/gatecli/doc.go` (+2 lines on a build whose shell could not start): forced by C1.
- **C4** `internal/gatecli/budget_test.go`, `TestBudgetRerunOnLocalSlots_ARefusedBuildLeavesTheBuildToTheNextSharedBuildTier`: traces to G1, "confirm the rerun path with a test".
- **C5** `internal/farmserve/handoff.go` `answerHandoff` (`handoff.Slots > s.opts.Slots`), plus the comments in `handOff`, the drain notice and the file header: traces to G2, the "larger one" option the Idea names.
- **C6** `internal/farmserve/doc.go`, `cmd/lymfarm/main.go`, `internal/farmwire/messages.go` comments: forced by C5.
- **C7** `internal/gatecli/farmssh.go` `offersSlots` (`farm.Slots >= slots`), the `startFarmOverSSH` comment and the `farmStartCmd` help: traces to G2. The hub side stops starting a server for the smaller count, so the count no longer flips.
- **C8** `internal/gatecli/pair.go`: `farmSlotsLine`, the printed line, the `farm_slots` result key and the help sentence. Traces to G2, "say in `pair` output which value holds".
- **C9** `internal/gatecli/farmdoc.go`, `docs/gate-farm.md`: forced by C5, C7 and C8. The `kill <pid>` way to lower the count follows from the larger-count rule.
- **C10** `internal/farmserve/handoff_integration_linux_test.go` (join row now 2 then 1, drain row renamed, unused `runtime` import dropped) and `internal/gatecli/farm_test.go` `TestOffersSlots` rows: forced by C5 and C7.

**Each decision and the changes that build it:**
- **G1:** C1, C4, with C2 and C3 forced. Built.
- **G2:** C5, C7, C8, with C6, C9 and C10 forced. Built.

**Findings:** none. Every hunk traces to G1 or G2 or is an edit those changes force, and both goal points are built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

One note outside a finding: `farmSlotsLine` (`internal/gatecli/pair.go:283-294`) states the rule, "the larger of its own count and N". It does not state the count the running server offers right now. That still answers which value holds, so it is no scope gap.

Tool calls: none. I created no throwaway repositories.
