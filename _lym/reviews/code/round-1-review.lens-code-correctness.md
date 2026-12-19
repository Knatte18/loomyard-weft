```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch, the case I ran, and the verdict**

- `resumeRestep` with a nil `deps.ResumeStop`, a blocked state, or a failed status that is not a resume stop: the watch resets and the arm goes on to the revive. Correct.
- `resumeRestep` on a re-halt at the same stop key after the child ran again: the watch stays `spawned`, so it does not spawn. Wrong (F1).
- `resumeRestep` with the driver strand live (an llm driver that reported the dead loop and parked): it reads as `atWork` on every due check, uses no attempt and never spawns. Wrong (F2).
- `resumeRestep` with the driver strand dead and the spawn refused: the attempt is counted, then the revive runs in the same check. A revived strand that turns live then reads as `atWork`, so it never spawns. Wrong (folded into F2).
- `resumeRestep` when `driverAtWork` errors, with and without a cancelled context: on cancel it hard-ends, otherwise `seamFailed`, and `nextAt` has already moved, so the next probe retries. Correct.
- `resumeRestep` when the spawn errors and the context is cancelled: it hard-ends. Correct.
- `resumeRestep` when the spawn is refused as owned elsewhere: it sets `ownedBy`, uses no attempt and returns (false, nil). Later checks skip on `ownedBy`. The behaviour is correct, but the doc says the run is paused, and `ownedElsewhere` pauses nothing (F3).
- `resumeRestep` with the spawn refused five times: attempts reach `resumeRestepAttemptCap`, it is no longer owed, and it stops. Correct.
- `resumeRestep` when the spawn succeeds: it sets `spawned`, records the spawn confirmed and returns true. `haltedStep` returns a nil end, which skips the revive and `binaryRestep`, and the Call yields. Correct, apart from F1.
- `haltedStep` ordering: on a spawning check the notices still go, because `noticeStep` runs before `runArm`. `restep.Stop` is left stale, which keeps `HaltQuiet` false until a later pass. Correct.
- `HaltQuiet` on the first pass after the failure: `restep.Stop` is stale, so it reads false. Correct.
- `HaltQuiet` with the resume re-step owed and due: false. Not yet due: true. Spawned or attempts used up: falls through to the existing checks. A hand-back halt (`restep.Off`) is still gated on the resume watch. A nil seam (`Stop` empty) leaves it unchanged. A record from an older build with no `resume_restep` key reads as zero. Correct.
- `HaltQuiet` while the driver strand stays live: it reads false once per notice probe, for as long as the halt lasts. Wrong (F2).
- `applyMemory` and `saveMemory`: the four fields round-trip, and a missing key reads as zero. Correct.
- `ResumeStopFailure` on the `loopExitStop` text with cause `loop-ended-by-lym-for-resume`: true. On the deliberate cause `loop-ended-by-lym`: false. On a blocked state: false. On an unrecorded write: the status is not failed, so false. Correct.
- `interruptedError` and `interruptedCauseText`: the message bytes are unchanged, and the existing `loopwait_test` wantError still matches. Correct.
- `reviveDeadDriver` move: the body is identical. Correct.

**Findings**

- **F1 — BLOCKING, design.** `internal/battenshed/innerrun_resumestop.go:52-60`. A second beam stop of the same child at the same row is never re-stepped.
  - The stop key is state, row and history length.
  - `WriteFailedStop` appends no history entry (`internal/shedengine/failedstop.go:81-96`), and an interrupted step in flight appends none either. So a re-stepped child that a second beam stop interrupts on the same row fails under the same key.
  - Only `resumeRestep` resets the watch, and it runs only from `haltedStep`. `runningStep` never clears it, so `spawned=true` survives a pass that sees the child running, and the run stays halted.
  - The test pins this as intended. `OncePerHaltAndAcrossARestart` in `internal/battenshed/innerrun_halted_test.go` (added at diff lines ~244-262) runs the harness's `call`, which ends each call with the child seen running and then halts it again at the same key. It then asserts spawns stays 1.
  - The Go driver re-steps every resume stop with no cap (`internal/sheddriver/driverules.go:274,307`), so this falls short of the goal's "as the driver's resume_stop row does".
- **F2 — BLOCKING, design.** `internal/battenshed/innerrun_resumestop.go:65-72` and `internal/battenshed/innerrun.go:649` (`driverAtWork`). The goal's own llm scenario never re-steps, and the dobby gives a pass on every probe.
  - The caller outside a Go driver that reports the dead loop is an llm driver's step. That driver then parks with its strand live, so `driverAtWork` reads true at every due check.
  - No attempt is spent, and `nextAt` advances one notice probe at a time, so the re-step stays owed with no end.
  - `HaltQuiet` reads false at each probe (`internal/battenshed/innerrun_haltquiet.go:84`), so the dobby gives a batten pass every notice probe for the whole halt.
  - `lym loom start` already resumes a parked live driver through its `parkedLive` branch, and replaces a retiring strand (`internal/loomcli/start.go:359-366` and the `parkedLive` branch after it). The guard keeps the bootstrap from ever reaching those branches.
  - The same applies after a refused spawn on a dead strand: the revive in the same check (`innerrun.go:917-919`) turns the strand live, and the re-step then waits forever.
  - Side evidence: the `refused_as_not_parked` and `refused_as_busy` fields in the Warn line (`innerrun_resumestop.go:75`) can only arise with a live strand, which the guard rules out.
- **F3 — LOW, consistency.** `internal/battenshed/innerrun_resumestop.go:44`. The doc says "a spawn refused as owned elsewhere pauses the run". `ownedElsewhere` "pauses nothing: the run is held" (`internal/battenshed/innerrun_owner.go:113-116`).

**Tool calls**

- One grep of `TeardownLoopID` callers and a read of `ownedElsewhere` in `innerrun_owner.go`. I needed it to check whether an owned-elsewhere refusal pauses the run, and whether a teardown stop could carry the resume cause. My context held neither.

I created no throwaway repositories.
