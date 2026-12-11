```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each changed function and branch of the diff with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`newAreaRig` appends `FABRIC_SKIP_PUSH=1` to `h.env`.** Correct.
  - Case: a host-side `lym config --set` commit runs `Commit`, then `SpawnDetachedPush`, which returns nil without forking when the variable is `1` (`internal/fabricengine/spawn.go:31`).
  - `rig.env` is `h.env` through the embedded `*areaHub`, so the variable reaches every host runner (`area_test.go:377,412,544`). It also reaches the `withSecrets`, `onFakePath`, `withAgent` and `offline` clones (`:601,1225,1556,1626`), and `second := *h` copies the header after the append (`:99`).
  - Panes drop the variable through `areaengine.Env`/`keepsInArea` (`env.go:106-162`).
  - No later step checks a push to `CodeBare` or `RecordsBare`; the only hit is the grant at `area_test.go:576`.
- **`TestArea` returns early when `!started`.** Correct for the case it targets, too broad for others (finding 2).
  - Case: the start refuses at `start.go:129`. `t.Fatalf` at `:625` makes `t.Run` return false, the flow returns, and the Cleanup still runs `area stop`.
  - Case: the start succeeds but a later `t.Errorf` fires (seccomp filter count at `:651`, a secret carried at `:697`, a missing env name at `:724`). `t.Run` still returns false and every later step is skipped, though the area is up.
- **`isChaseWait` / `isSweepWait` at the boundaries.** Correct.
  - 10 s (`sweepConfirmInterval`), 30 s and 50 s (`sweep.go:16-20`) are inside the sweep range (8 s, 50 s].
  - 1 min to 8 min falls only in the chase range, so the two sets do not overlap.
- **`stepUntilUnanswered` when `awaitEvent` fails.** Correct.
  - `t.Fatalf` runs `Goexit`, the deferred `close(stop)` runs, `AdvanceByWaitsWhere` returns on `done` (`creelfake.go:435,455`), and `&lt;-stopped` joins.
  - The old helper leaked its goroutine on this path.
- **`stepUntilUnanswered(thirdForward.ID, isSweepWait)`, holder-gone step.** The missed-rearm race is fixed, but the step no longer isolates the sweep (finding 1).
  - The loop steps only when a new sweep wait appears, so a step can no longer land before the sweep rearms.
  - Stepping has no bound other than 10 real seconds.
- **`stepUntilUnanswered(secondForward.ID, isChaseWait)`.** Correct; it behaves the same as the old `chaseUntilUnanswered`.
- **gatecli passed-lease step.** Correct.
  - Case: `holdRun` returns only after `waitInvocations(before+1)`, so the tier is running (`detachfront_integration_test.go:382`).
  - `expireLease(time.Now())` moves the deadline to now minus 1 s (`detachrun.go:160-165`). The runner's `cancelOnPassedLease` reads `leaseLapsed` once per period, cancels, and the run exits `{Code:1, Abandoned:true}`.
  - The capped call has already answered, so no later lease write undoes the expiry.
  - The 1-minute grace bounds nothing the step waits for.
  - Lines 276 and 731 of the same file use the same pattern.
  - A failed `expireLease` is reported through `t.Fatal`.

**Findings**

1. **MEDIUM, design.** `internal/autonomyengine/module_test.go:411` (helper at `:253-269`).
   - The holder-gone step can pass through the chaser instead of the sweep.
   - `forwardOf` reads the third forward as the orch (`module_test.go:227-229`), so the chaser arms a wait of 1 to 8 minutes for it.
   - `stepUntilUnanswered` keeps stepping by sweep waits of up to 50 s until the 10 s real-time deadline. `Clock.Advance` fires every timer that falls due (`creelfake.go:410-424`), so the summed steps pass the chaser's deadlines.
   - The chaser then settles the forward `unanswered` with its own reason. The sweep instead settles through `settleUnansweredLocked(msg.ID, UnansweredHolderGone, …)` (`sweep.go:~264`), and both write the same event, `eventUnanswered` (`chase.go:33,270`).
   - `awaitEvent` matches only the event name (`module_test.go:298-300`), so a broken removed-holder sweep would still pass the step the comment calls "settled as holder-gone" (`:406`).
   - The old two-step version (about 100 s at most) stayed under the chaser's chain.
   - Fix: assert the logged event's reason is `UnansweredHolderGone`, or stop stepping once the sweep has run its `goneAfterSweeps` confirming sweeps.
2. **LOW, design.** `internal/areacli/area_test.go:728-731`.
   - `if !started { return }` gates on any failure of the start subtest, including soft `t.Errorf` checks made after the area is up (`:651,659,666,687,697,717,724`).
   - In such a run every later step is skipped though it would run for real. The comment's reason, that each would only wait out its bound, holds only for a failed start or boot.
   - The test still fails, so no check is lost from pass or fail; only the failing run's diagnostics shrink.
   - Fix: return only when the start or boot itself failed, for example by recording a flag after the boot call succeeds at `:632-635`.

**Tool calls**

1. `module_test.go:225-246` and `creelengine/sweep.go` (constants, `releaseGoneHolder`), with a grep of `chase.go`: whether the chaser arms for the third forward and what tells a holder-gone settle apart. The manifest lacked the creel sweep and chase code.
2. `sweep.go:14-30`, `240-275` and the `chase.go` event lines: the sweep intervals and the settle reason. These were not in the manifest.
3. Grep of `leaseLapsed`, `leaseHolds` and `expireLease` callers in `internal/gatecli`: how the runner watches the lease. The runner side was not in the manifest.
4. `detachrun.go:420-445` (`cancelOnPassedLease`): confirms the runner polls and cancels once the lease has lapsed.
5. Grep of `Bare`, `ls-remote` and `origin/` in `area_test.go`: whether any later `TestArea` step checks a push that `FABRIC_SKIP_PUSH` would suppress.

I created no throwaway repository.
