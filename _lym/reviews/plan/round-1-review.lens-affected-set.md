```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change the cards make, I listed what reads or asserts it, and which cards cover that.

Per change, the set found and the cards that cover it:

1. **Card 6 adds the `Deps.FreshLockWait` field.**
   - Readers: `daemon.run`, the production builder `internal/beamcli/dobbydeps.go:445`, and `loop_test.go`.
   - No reflective Deps seam test turned up: the `NumField` hits in `cmd/lym/registration_test.go:27` and `testonlycode_linux_test.go:275` are AST scans of other things.
   - No doc or `pattern/` text names the dobby's fresh-start wait or `lock.ProbeGrace`.
   - Covered by cards 6 and 9; held.
2. **Card 6 moves the lock-wait choice out of `loop.go`.**
   - `cmd/lym/daemonwakeups_test.go:34` lists `internal/dobbyengine/loop.go` as a file holding an unbounded wait. The file stays, so the list still holds.
   - Held; no card needed.
3. **Cards 8 and 9 change tests.** Card 8 moves `TestStallChain_*` and `TestOperatorStepHalt_*` from tier 1 to tier 0, and card 9 deletes `releaseLoopLockAfterProbeGrace` and `loopLockHoldTime`.
   - The only references are in their own files: `stallchain_test.go`, `knockoff_relay_test.go` and `loop_test.go`.
   - No `cmd/lym` allowlist, gate file or `pattern/` text names them.
   - Covered by cards 8 and 9; held.
4. **Card 14 deletes six wired tests.**
   - The only references are each test's own doc comment in its own file: `pausehold_test.go`, `predrive_test.go`, `continue_pass_test.go:27,176`, `step_test.go:76` and `reopen_window_test.go:93`.
   - No `pattern/` background and no other Go comment cites them.
   - Covered by card 14; held.
5. **Card 14 moves helpers into `rig_test.go`.**
   - `newFakeReceiver` callers: `awaiting_test.go`, `catchup_test.go`, `cli_test.go`, `continue_pass_test.go`, `driverdeps_test.go`, `owner_readopt_test.go`, `owner_test.go`, `pausehold_test.go`, `predrive_test.go`, `reopen_window_test.go`, `run_test.go` and `step_test.go`.
   - `wiredPrime` callers: `reopen_window_test.go` and `wire_seams_test.go`.
   - `newPreDriveReceiver`, `writeBattenSeed` and `requireNoStatus` callers: `predrive_test.go` only.
   - Every caller is in the same package, so all keep compiling. Card 14's account of the callers is incomplete (finding 1).
6. **Card 15 makes the bare-shape `copyHub` callers copy `bareHub`.**
   - `copyHub(t, hubforge.Shape{Anchor: "."})` callers: `createflow_integration_test.go:65`, `landpull_integration_test.go:46`, `passgate_integration_test.go:30` and `teardownflow_integration_test.go:292`. The definition is at `flowrig_integration_test.go:30`.
   - Each registration is declared as a `var` in `flowrig_integration_test.go:45-71`, and `testmain_integration_test.go` holds no list of registrations, so a new `bareHub` needs no other edit.
   - After the swap, `copyHub` keeps no caller in a flow file. Card 17 deletes it when none is left.
   - Covered by cards 15 and 17; held.
7. **Card 15 moves `seedBeamFlowBoard` and the `dobbyFlow*` helpers.**
   - Callers: `beamflow_integration_test.go` and `dobbyflow_integration_test.go` only.
   - Covered by card 15; held.
8. **Card 16 drops subtests and deletes `TestCommandRunners_DropTheStrand`.**
   - `TheFourVerbsRefuseFromTheRecordsPrimeAndSeedNothingThere` is a step at `createflow_integration_test.go:170`, and `pattern/PATTERN-pair-remote.md:205` cites it.
   - The other subtests and `TestCommandRunners_DropTheStrand` have no reader outside their own files. The `beamfork_test.go:71` hit is a different row name, `BeamHeldByItsLandingNamesTheLandingAndTheMembersCancel`, which card 16 does not touch.
   - Covered by card 16; held.
9. **Cards 10, 17 and 22 cut by the redundancy report.**
   - `pattern/` citations of package tests: `PATTERN-bolt-squash.md:19`, `PATTERN-owner-machine.md:99`, `PATTERN-tent-exits.md:52`, `PATTERN-run-fsm.md:40,82` and `PATTERN-pair-remote.md:205`. The `TestMain` citations in `PATTERN-test-speed` and `PATTERN-test-isolation` cite a test no cut card deletes.
   - Go comments in the three packages that name another test: `pauselift_test.go:140` and `wire_test.go:782`. The latter names `TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun`, which the plan keeps.
   - Each cut card names the `pattern/` citations of its own package, and card 16 takes `PATTERN-pair-remote.md:205`.
   - Gap: no cut card carries the Scope bullet's Go comments (finding 2).
10. **Cards 13 and 18 shrink files on the ratchet.**
    - `cmd/lym/filelength_test.go:28-30` pins `arm.go` at 1106 lines and `innerrun.go` at 1225.
    - I could not read whether the ratchet makes a shrink lower the pinned figure, so whether `cmd/lym/filelength_test.go` needs an edit no card lists is unconfirmed.

Findings:

1. **LOW, consistency.** Card 14 (`_lym/plan/14-batten-tier0-rig-wiring.md`) names too few callers of `newFakeReceiver` and `wiredPrime`.
   - The card names only `run_test.go`, `wire_seams_test.go`, `driverdeps_test.go` and three tests of `predrive_test.go`.
   - The search found 12 files calling `newFakeReceiver` and `reopen_window_test.go` calling `wiredPrime`.
   - Every caller is in the same package, so nothing breaks, but the claim is false as written.
   - Evidence: the grep of the callers of the moved helpers over `internal/battencli/*_test.go`.
2. **MEDIUM, design.** Cards 10, 17 and 22 carry the Scope bullet's citation fix only for backgrounds under `pattern/`.
   - The bullet also covers comments in the three packages that name a deleted or renamed test.
   - The cut cards' search is a `grep -rn` over `pattern/` only, so a Go comment in a surviving file that cites a test the report deletes is left stale. `wire_test.go:782` is the one instance today, and its target stays. Whether any other goes stale depends on what the report deletes.
   - Fix: add to each cut card's step 3 a `grep -rn` over its package for each deleted test name.
   - Evidence: `decision-record.md:20`; card 10 `:621-623`, card 17 `:1059-1061`, card 22 `:1327`; the comment scan over `internal/{dobbyengine,battencli,battenshed}/*.go`.

Outside this lens: `pauselift_test.go:140` cites `TestChildStartArgs_DoNotWaitForThePark`, which no package defines. That comment is stale already, before any card runs.

Tool calls:
1. Searched the tree, excluding `docs/research`, for every file naming the tests and helpers cards 8, 9, 14 and 16 delete or change tier. The pre-read covered only `pattern/` and in-package comments.
2. Printed the matching lines in `beamfork_test.go`, `createflow_integration_test.go`, `step_test.go`, `reopen_window_test.go` and `continue_pass_test.go`, plus `cmd`/testkit allowlists naming the retiered files. The first call gave only file names.
3. Searched `cmd` for guards listing package files, reflective Deps tests, and the hub registrations in the battencli rigs. The manifest lacked the repository guards and how registrations are wired.
4. Read the battencli TestMain registration use, `cmd/lym/registration_test.go:15-40` and the `unboundedWaitFiles` list in `cmd/lym/daemonwakeups_test.go`, to settle what each guard in call 3's hits checks.
5. Searched `doc.go`, `dobbydeps.go` and `pattern/` for the dobby lock wait and any tier claim about dobbyengine. The manifest held no doc reader of card 6's change.
6. Listed the callers of each helper cards 14 and 15 move. The manifest held only their definition sites.

I created no throwaway repository.
