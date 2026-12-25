```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **Placement messages use `runLabel` instead of `tierName`.**
   - Set: `farmchoice.go` (`failPlacement`, `awaitPeers`, `moveLine`, the request-failed line), `farmroute.go`, `farmattempt.go` (`markToolchainCrash`), and the assertions on these texts.
   - The assertions are `farmchoice_test.go:577` and `:586`, and `farmrun_integration_linux_test.go:999` and `:1768`. The label of a listed run is unchanged, so they still hold.
   - Docs: `docs/gate-farm.md:999`.
   - Covered.
2. **Rerun line on a peer has new wording, is printed before placement, and leaves out the faulted machine.**
   - Set: `farmroute_integration_linux_test.go:424` asserts the kept prefix "running it once more on a connected peer". `farmdoc.go` and `gate-farm.md:996` describe it.
   - Covered.
3. **`handOver`: a drained peer stays a candidate once, and `rerunOnPeer` loops.**
   - Set: the "tries the next connected peer" text is asserted by no test. The one asserted text, "waits for that peer to take runs again", is kept.
   - `farmrun_integration_linux_test.go` `runOnTheFarmThroughAListenerRestart` waits before a grant, so it is unaffected.
   - The budget re-run refused by a drain (`gate-farm.md:801`) is unchanged and still true.
   - Covered.
4. **`namePassedOver` line.**
   - Set: silent rows in `TestPlacement`, `farmdoc.go`, `gate-farm.md`.
   - Covered.
5. **`toolchainCrash` and `markToolchainCrash`: wider detection, new signature, new wording.**
   - Set: the one production caller, `TestToolchainCrash`, `TestRunFarmAttemptJudgesOnTheCallersSide`, `farmdoc.go`, `gate-farm.md`.
   - `farmdoc.go` and `gate-farm.md` are left wrong in places (findings 1 and 2).
6. **`judgeRepeatedCrash` clears `record.ToolchainCrash` and sets the outcome `failed`.**
   - Set: `runlog.go:140`, `report.go:293`, the `toolchain_crashes` text in `doc.go`, `farmdoc.go:637`.
   - Not covered (finding 3).
7. **`holdsNoTierTest` in `farmBar` and `needsPeer`.**
   - Set: `farmBar` callers `placeRun` and `needsPeer`. `farmroute_test.go` and the scripted integration tiers use `{targets}`, so they are unaffected. `farmdoc.go` describes it.
   - Covered.
8. **`settleLiveFixer` signature, `cardFixerKit.content`, `fixer-start.json`, the new report line.**
   - Set: one caller, one production constructor of the kit, the test rig, `doc.go`.
   - Covered.
9. **`SleepSlack`.**
   - Set: `ratchet.go:46`, `lowerCounts`, `baseline_test.go:128-147`, `budgetdoc.go:83`, `gateslot/doc.go:262`, `template.yaml:7`, `PATTERN-test-speed.md:421`.
   - The baseline test's rows still hold: the slack at 100 is about 30.6, so 90 stays at 100 and 50 lowers. No remaining text quotes the old figure.
   - Covered.
10. **File length guard markers.**
    - Set: `PATTERN-file-length.md`, three passages in `PATTERN-test-speed.md`, the `PATTERN.md` entry (which states no key), the watch and only scanners, `clitree_test.go`.
    - Covered.
11. **Stencil wording, declared PATTERN changes, `Pattern-Departure:` trailers.**
    - No stencil changed, and the directive declares no PATTERN change. No commit in the range carries a departure trailer.
    - Nothing to flag.

**Findings**

1. **LOW, consistency, `internal/gatecli/farmdoc.go` ("# Farm" text, around line 640).**
   - Summary: the inserted sentences break the next sentence's antecedent, so the package doc now says the opposite of the behaviour.
   - Evidence: "So does a build step that read a damaged file of the farm's build cache." used to follow "A Go toolchain crash … judges no code". It now follows "A crash that the rerun repeats on another machine is a failure of the code." It therefore reads as if a damaged build cache is a failure of the code.
   - The code gives that case no verdict: `farmattempt.go`, `case farmcore.EndCacheFault`, and the `farmattempt_test.go` row "a build step that read a damaged build-cache file of the farm is no verdict".
   - Fix: move the sentence back beside "judges no code", or write "A build step that read … judges no code either."

2. **LOW, consistency, `docs/gate-farm.md:1002`.**
   - Summary: "The run is repeated on another host before any fixer runs" is not true for a call kept off the hub's machine while only one peer is up.
   - Evidence: such a call reruns on the machine that crashed. See the fallback to `DecideRoute(facts)` in `farmchoice.go` `decideRoute`, and the `TestPlacement` row "ARerunTakesTheMachineThatFailedItsFirstAttemptWhenNoOtherIsUp". Line 996 of the same section limits the rule to "while one is up".
   - Fix: carry the same limit in this sentence, and say that a crash repeated on the same machine is a farm fault.

3. **LOW, consistency, `internal/gatecli/farmfault.go:120` (`judgeRepeatedCrash`), against `internal/gateslot/runlog.go:140`.**
   - Summary: a repeated crash now clears `ToolchainCrash`, but the record field's doc still says it is set for every farm attempt in which a toolchain program crashed.
   - Evidence: `runlog.go:140-141` says "ToolchainCrash is set on the record of a farm attempt in which a Go toolchain program … crashed". `farmfault.go:119-120` sets `Outcome = "failed"` and `ToolchainCrash = false`. `report.go:291-296` counts only no-verdict records, so the second machine's crash is missing from `toolchain_crashes`. The report text in `doc.go` says "One in which a Go toolchain program crashed counts in `toolchain_crashes` too, so repeated faults of one machine show."
   - Fix: state the exception in the field's doc, that a crash a second machine repeats is a failed run and carries no mark.

**Tool calls (6)**

1. Grep for the changed message texts across the repository: the manifest held only some of the tests that assert them.
2. `docs/gate-farm.md` 770-830 and 940-1040, plus a grep for crash and drain: the context held only the diff hunk of that doc.
3. Grep for the guard markers and for sleep-time texts: to find other rule documents, template text and tests that quote them.
4. `cardtiers.go` 60-260, plus a grep for `{test_targets}` in tests and for run-directory file names: to find readers the new bar and the new file could affect.
5. `runlog.go` 128-150, `report.go` 280-305, and the listener restart test: readers of `toolchain_crash` and the drain test were not in context.
6. `farmroute_integration_linux_test.go` 330-640: the scripted fallback cases that assert the rerun text were not in context.

I created no throwaway repository.
