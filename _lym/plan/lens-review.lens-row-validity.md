```yaml
lens: row-validity
outcome: reported
```

Row-validity review of the plan in `_lym/plan/`: whether each planned test row reaches the branch it claims, would fail if the code were wrong, and is needed.

**Findings**

1. **BLOCKING** — Card 6: the new `TestNotifyHalt_CarriesTheRunsAutonomy` case asserts the wrong receiver.
   - In this test the run `halt-task` has the beam `halt-beam` as its parent (`internal/orchcli/notifyhalt_integration_test.go:42-43`).
   - Card 5's rule resolves to the module of the run's parent dobby. That is `<shortname>:halt-beam:AUTONOMY`, not `<shortname>:AUTONOMY`.
   - The dobby lock and tick record must sit under `halt-beam`'s dobby geometry, which the card does not say.
   - As written, the case fails, or it passes only once rewritten against another hub shape.

2. **BLOCKING** — Card 10: `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` has expectations the card does not update.
   - The card updates the main rows only. The refused row's inner `later` loop (`internal/beamcli/dobbynoticestamp_integration_test.go`, "the value is refused again") posts a watch line under a refused value. That line now reads unread, so `autonomy-route` answers lym (`full`) and the line goes to the module. The test still expects `<line>; autonomy: off` from `:task1:DOBBY`.
   - The second subtest, `RunListingPostsARefusedAutonomy`, also posts `RunWatch.Post` under the refused value "maybe". It expects `{":DOBBY", "the run halted; autonomy: off"}`, which now arrives as an `[autonomy] run-watch task1:` mail from `:AUTONOMY`. The card does not name this subtest.

3. **BLOCKING** — Card 10: `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone` now runs the module's `Tick` against a hub with no creel daemon.
   - That `Tick`'s `ReadAll` goes through `creelcli.NewScopedProgramClient`, which starts a daemon when none answers (`internal/creelcli/goclient.go`, `newGoClient`). The test would then leave a process behind.
   - Or `Tick` returns an error, and the existing `primeDeps.Tick(...) want nil` check fails (`internal/beamcli/dobbydeps_integration_test.go:318-320`).
   - The card says neither how the module's creel call is faked here nor what `Tick` returns when the mailbox read fails.
   - The test's name ("ABeamsTickNone") and its nil-`Tick` assertion become false, and no rename is listed.

4. **MEDIUM** — Cards 6 and 9: no row makes the `AUTONOMY` program read before a strand posts to it.
   - Creel takes a program as a receiver only once it has read (decision record Constraints, Fact from `internal/creelengine/fold.go:672-673`, `pool.applyRead` setting `p.programs`).
   - In card 9, the asker posts its question to `ly:AUTONOMY` before the first `Tick` reads the mailbox.
   - In card 6, the `TestNotifyHalt_CarriesTheRunsAutonomy` case and the `TestCreelCLI` `--parent` subtest only write a fresh tick record. A tick record does not make creel's program known.
   - If creel refuses the post, all three rows fail. Each needs a prior program read listed in its setup.

5. **MEDIUM** — Card 9, `TestModule_RelaysAQuestionThroughTheOrch`: the never-answered row cannot reach creel's chases as written.
   - `isChaseable` requires `Status==StatusRead` by the strand holder (`internal/creelengine/chase.go`, `creelengine#isChaseable`). The row never has `ly:orch` read the second forward, so the fake clock passing the chase window settles nothing.
   - The `holder-gone` row has the same gap. `UnansweredHolderGone` means "the holder was removed after reading the message" (`chase.go`, constant comment), and the card only removes the orch from the listing.
   - Both rows need the orch to read the forward first.

6. **MEDIUM** — Card 9: `Deps.Runs` and `Deps.Record` have no stated nil meaning, and the test does not say it supplies `Runs`.
   - `settleForwards` drops an entry "whose run is no longer among `Deps.Runs`". With a nil or empty `Runs`, every relay entry is dropped before the relay row can pass.
   - The card lists only the level seam for the test.

7. **LOW** — Card 9: the test adapter that implements `Creel` over `*creelengine.Store` as `ly:AUTONOMY` is a new helper the rows need. The card names it but declares no handle for it.

8. **LOW** — Card 9: `TestModule_RelaysAQuestionThroughTheOrch` is tier1, but it spawns nothing: an in-process store, `creelfake` delivery and clock, a temp directory. PATTERN-test-speed's "`tier0` tests spawn nothing" fits it at tier0. tier1 adds build and vet cost for no reason.

9. **LOW** — Card 3 (test economy): `TestStore_ProgramHeldQuestion` is a new top-level test.
   - Its `AwaitsReply` and `OpenQuestions` checks are rows for the existing table tests `internal/creelengine_test#TestStore_AwaitsReply` and `#TestStore_OpenQuestions` (`awaitsreply_test.go:16`, `:117`). Those already take a per-row `setup func(t, e *env)`.
   - Only the `SettleUnanswered` refusals and the settle path need a test of their own.
   - The "program's `ReplyWith` ends the hold" row repeats `AnAnswerTheAskerReadEndsTheWait` with a program holder in place of a strand. `ReplyWith` only checks `Holder == sender.Name`.

10. **LOW** — Card 5 (test economy): `TestRunPostReceiver` calls `RunPostReceiver(location, run, signer, orch, now)` directly.
    - "a `--parent` post", "a halt notice", "a hold notice" and "an absent pair's halt notice" are the same input: run `p`, a non-`AUTONOMY` signer, the same orch. They are one row, not four.
    - The distinction between those call paths is card 6's, and its tests cover it.

11. **LOW** — Card 3: the guard that stores a `Fallback` only when it names a strand and the receiver is a program has no row.
    - It bounds what a poster can redirect, so it is not critical by the rubric. It is noted only because card 3's Intent states it as the bound.

Tool calls beyond my inherited context:
- Read `awaitsreply_test.go`'s head, `newEnv` in `verbs_test.go`, the package clauses, and the heads of `TestSweep_RemovedHolders` and `TestScheduler_Chases`. My context lacked the creel test harness and these tests' shape.
- Read `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone`, `TestNotifyHalt_CarriesTheRunsAutonomy`, `dobbyengine.Live` and `hubgeom`'s autonomy reads. My context lacked these test bodies and read paths.
- Read `lock.TryAcquireWriteLock`'s implementation, to check whether a lock held in the test's own process reads as live. It uses flock, so it does, and that raised no finding.
- Grepped creel's program-mailbox registration (`fold.go`, `verbs.go`), to check whether a post needs the program receiver to have read first.
