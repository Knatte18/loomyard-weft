```yaml
lens: code-affected-set
outcome: reported
```

The lens is code-affected-set: what the diff's changes force outside the lines it touches. I found one BLOCKING defect, a Windows kill-on-close job, and one LOW finding covering stale comments at six sites.

**Per change, the set found, covered or not**

1. **`LoopSpec.InProcess`, `runLoopInProcess`, and drive setting `c.spec.Loop.InProcess = true`.**
   - `runLoop` callees reached in the driver process:
     - `proc.HoldNamedJob` under `LoopSpec.JobName`: **not covered**, see F1.
     - `recordTerminatingSignals`/`raiseSignal`, the loop lock and the pid record: covered, since `killLoop` and `loopLockOwner` read the driver's pid consistently.
   - Hooks the loop runs:
     - `loopLockExit`/`selfLockOwner`: the owner is now the driver, and it matches the parent-lock owner `loopLockOwner` writes, so the behaviour is covered. Its doc comment is stale (F2).
     - `OnStart` (`registerRunProcess` with `RoleLoop`) is skipped. No `EndRole`/`SuspendRole` of `RoleLoop` exists, and teardown and cancel end the driver through `EndSparing` before `killLoop`. Covered.
   - Beat readers (`battenshed.DriverBeatLive`, `HaltQuiet`): beat rewritten every `waitPollCeiling`, within `DriverBeatStale`. Covered.
   - Pattern backgrounds:
     - `PATTERN-daemon-wakeups`: fixed 30 s wake, no ticker, spawns nothing. Covered.
     - `PATTERN-shed-driver` import allowlist: only stdlib `runtime/debug` added. Covered.
     - `PATTERN-child-processes`: driver already registered for its run. Covered.
   - Docs:
     - `shedverbs/doc.go` gained its paragraph.
     - `loomcli/doc.go` gained its line, but that line is ambiguous (F2).
     - The comments at the other F2 sites were left stale.
     - The `docs/` overview and glossary describe nothing the change breaks.
   - Tests: one envelope-currency row added. The existing rows are unchanged; `wantSpawned` keeps them at 1, so nothing is loosened.

2. **Start heap report (`startheap.go`, the root pre-run hook, the test).**
   - The env name is one named constant, and no repository env registry exists.
   - Test-only helpers live in the `_test.go` file. The test file names tier1, and the waiting-annotation users are all reached by the walk.
   - `PATTERN-test-only-code`, `PATTERN-code-conventions` and the tier lint are all met. Covered.

3. **Lazy hubview templates and markdown renderer.**
   - Every `request.template`/`writeFragment`/`dev.parse` caller now calls the func.
   - No `template.Must` package var is left in `internal/`, and `hubview/doc.go` is updated.
   - Tier0 panel tests (`board_test`, `cost_test`, `farm_test`, `gateruns_test`, `inbox_test`, `layout_test`, `runspanel_test`) still parse the templates. Covered.

4. **Commit messages and trailers.** No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer is present and none is needed. No declared PATTERN changes are listed. Covered.

**Findings**

- **F1 — BLOCKING, design.** Location: `internal/shedverbs/loopwait.go:273` (the `runLoop` call in `runLoopInProcess`), reached through `internal/loomcli/drivewiring.go:80`.
  - On Windows the in-process loop runs `proc.HoldNamedJob(loop.JobName)` in the driver's own process (`internal/shedverbs/loop.go:292-298`).
  - That call assigns the calling process to a `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` job, and its release closes the only handle (`internal/proc/namedjob_windows.go:31,63-71`; contract at `internal/proc/tied.go:103-111`).
  - The deferred release at `runLoop`'s return therefore terminates the driver itself after every loop.
  - The loop's envelope stays undelivered and the run is left with no driver.
  - Before this change the job held only the loop process, which ends at that point anyway.

- **F2 — LOW, consistency.** Comments that describe the loop's process as a separate detached process are now wrong or ambiguous for an in-process loop:
  - `internal/loomcli/looplock.go:41`: "the loop's hooks run in the loop process, so the owner they name is the loop". They now run in the driver.
  - `internal/loomcli/landingparentlock.go:96-98`: "The process is the run's detached loop when its pid record names a live loop". For a Go run the record names the driver.
  - `internal/shedverbs/loopwait.go:1-2`: the file header says the waiter "starts or follows the detached loop" and that the loop is one "which the waiter spawns".
  - `internal/shedverbs/loop.go:249` and `:267`: "runLoop is the detached loop", and "A panic outside the stepping … is not recovered". `runLoopInProcess` now recovers it.
  - `internal/shedverbs/doc.go:112`: "Spec.Loop.OnStart runs once in the loop and once in its keeper".
  - `internal/loomcli/doc.go:313`: "The step loop it starts runs in its own process" reads as a separate process.

**Tool calls**
1. Grepped for an env-var registry, docs mentioning the keeper, and hub-view template rules: the context had no registry or doc search.
2. Grepped `docs`/README for until-stop, keeper lines in the package docs, and `shedcli` `reportArmFailure`: to find doc and reader members of the set.
3. Grepped the overview and glossary for keeper and loop-process wording: to check whether the docs describe a Go run's keeper.
4. Read the overview's loop section and its drive mentions: to confirm the doc wording is not left wrong.

No throwaway repositories were created.
