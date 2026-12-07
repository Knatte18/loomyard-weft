```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff changes through concrete inputs and failure cases.

**Per function or branch: the case run, and the verdict**

- `Run`, lock not acquired: logs at Info and returns `reasonLockHeld` with nil error, writing nothing to the ledger. Correct.
- `Run`, lock lost on the re-lock after a level pass: returns `""`, nil. Correct.
- `Run`, a pass stopped or failed: calls `noteDeclined`, then returns `why.reason` and err. Correct.
- `noteDeclined`, empty reason and nil err: writes nothing. Correct.
- `noteDeclined`, empty reason and a cancelled context: writes nothing. Correct.
- `noteDeclined`, empty reason and a failed `Ahead` read: writes `stoppedPrefix + err`. Correct.
- `noteDeclined`, failed ledger write: logged at Warn. Correct.
- `recordDeclined`, entry absent or not owed: returns false. Correct.
- `recordDeclined`, a same-reason rewrite: no change. Correct.
- `recordDeclined`, a recorded CheckStop met by a plain reason: CheckStop kept. Correct when serial.
- `recordDeclined`, concurrent writers: NOT correct. The CheckStop and owed tests run on an unlocked read, and the `Update` closure overwrites without testing them again (finding 1).
- `pushUntilLevel`, the `whyNotPush` reason and error branches: correct.
- `pushUntilLevel`, `errPauseHolds`: returns `reasonPaused`. Correct.
- `pushUntilLevel`, `errParentRefused`: returns `reasonParentRefused`. Correct.
- `pushUntilLevel`, guard stop: returns the stop with `checkStop` set and `stop.cause`. Correct.
- `pushUntilLevel`, a stop from a failed pause read: decline empty and the cause returned, which `noteDeclined` writes as "its pusher stopped on: …". Correct.
- `markOwed`, a fresh entry: sets `FirstOwed`. Correct.
- `markOwed`, an owed entry with no reason: returns early. Correct.
- `markOwed`, an owed entry holding a CheckStop: clears it before the pause read and the guard. This feeds finding 2.
- `awaitMark`, condition stops while waiting: returns the reason. Correct.
- `recordAttempt`, landed push: `LastFailure` cleared. Correct.
- `recordAttempt`, owed failure: interval doubled and `LastFailure` set. Correct.
- `recordAttempt`, non-owed failure: `LastFailure` set, interval unchanged. Correct.
- `settleLevelEntry`: clears the three new fields. Correct.
- `whyNotPush`, worktree gone: returns `reasonGone`. Correct.
- `whyNotPush`, the gone read fails: returns the error. Correct.
- `NewDeps.Conditions`, refused: returns `reasonRefused`. Correct.
- `NewDeps.Conditions`, prime: returns `""`. Correct.
- `NewDeps.Conditions`, hand-over mark: returns `reasonHandedOver`. Correct.
- `NewDeps.Conditions`, mark read fails: returns the error. Correct.
- `attemptPush`, guard error: wrapped with `check:true`. Correct.
- `attemptPush`, pause-read error: wrapped with `check:false`. Correct.
- `start`, refused with no entry: `declineStart` writes nothing and returns false. Correct.
- `start`, refused with an owed entry: reason recorded. Correct.
- `start`, `declineStart` write fails: start returns (false, err). The callers in `loomcli/wiring.go:231`, `battencli/commitstatus.go:174` and `RestartPusher` only log it. Correct.
- `pairHeld`, holds: returns `reasonPaused`. Correct.
- `pairHeld`, run paused with CheckStop: returns `entry.Declined`, and `declineStart` then changes nothing. Correct.
- `pairHeld`, run paused without CheckStop: falls through to the hand-over read. Correct.
- `pairHeld`, ledger read fails: returns the error. Correct.
- `readPause`, hub entry: holds and runPaused both set. Correct.
- `readPause`, Bolt hold of the slug: holds set. Correct.
- `readPause`, plain pause of the run: runPaused only. Correct.
- `readPause`, another pair's pause: nothing set. Correct.
- `readPause`, unreadable record: returns the error. Correct.
- `prePushCheckOf.pause`, run already covered: skips `PausePair`. The guard still posts "paused before its push" (finding 3).
- `prePushCheckOf.pause`, unreadable pause record: `pauseCovered` reads false, so `PausePair` runs. Correct.
- `newPusherPrePushCheck.skip`, paused pair: the check is not skipped. Correct.
- `owedLine`, worktree gone, refused, declined, last failure, no attempt and default: each correct.
- `owedLine`, retried flag on a Declined written by `stoppedPrefix` after a transient failure: wrong (finding 4).
- pusher verb, err set: prints `output.Err`. Correct.
- pusher verb, declined set: prints `output.Ok{declined}`. Correct.
- pusher verb, neither set: prints nothing. Correct.

**Findings**

1. **LOW, design, `internal/runpusher/run.go` `recordDeclined` (lines 293–311 of the diff).** The precedence and owed tests run on a `pushledger.Read` taken outside the ledger lock. The `Update` closure then writes `Declined` and `CheckStop` without testing either again.
   - A `declineStart(reasonPaused)` from a dobby tick that races a pusher writing its CheckStop overwrites that CheckStop with `CheckStop=false`.
   - The held start is then lost. Once the hub pause lifts while the run pause stands, a pusher spawns, runs the check again and posts another stop notice.
   - The race can also write `Declined` onto an entry that `settleLevelEntry` just left held and not owed.
   - Fix: make both tests inside the `Update` closure.
   - Evidence: `run.go` `recordDeclined` (diff piece 005, lines 293–311) and `pushledger/ledger.go:123-148`.

2. **LOW, design, `internal/runpusher/run.go` `markOwed` (diff lines 407–425).** A pusher that serves the target clears CheckStop before `attemptPush` reads the pause.
   - Case run: a pusher started by `--push-now` under a hub pause with a run pause standing. `markOwed` clears CheckStop, `PauseHolds` stops the pusher, and `recordDeclined(reasonPaused)` replaces the check-stop reason.
   - The underlying cause stops showing in the summary, which the change description says the ledger keeps.
   - After the hub pause lifts, the run pause alone no longer holds the start. The check runs again and mails again.
   - Evidence: `run.go` `markOwed` and the `pushUntilLevel` order `markOwed` → `awaitInterval` → `attemptPush` (piece 005, lines 345–378).

3. **LOW, design, `internal/loomcli/prepush.go` `prePushCheckOf.pause` together with `guard`.** When a pause already covers the run, `pause()` returns nil without pausing anything.
   - `guard` still posts "&lt;slug&gt;: paused before its push: …", so the orch is told this check paused a run it did not pause.
   - That run's resume does not clear a pause the notice implies exists, because the standing pause is someone else's.
   - Evidence: `prepush.go` `pause` closure (diff 003) and `guard`'s `line := fmt.Sprintf("%s: paused before its push: %s", …)`.

4. **LOW, design, `internal/dobbyengine/pushsummary.go` `owedLine`.** Any non-empty `entry.Declined` is read as not retried.
   - That includes the `stoppedPrefix` reason `noteDeclined` writes for a transient read or push failure, such as a failed `Ahead` read: "its pusher stopped on: …".
   - The dobby's next tick restarts that pusher through `StartIfAhead` in `battencli/dobbyreads.go:485`, so the branch is retried.
   - The summary still prints "lym retries only a branch whose pusher retries it, so each other one needs the step its reason names", and that reason names no step.
   - Evidence: `pushsummary.go` `case entry.Declined != "": … false` and `run.go` `noteDeclined`'s `stoppedPrefix + err.Error()`.

5. **NIT, design, `internal/runpusher/run.go` `pushUntilLevel`, guard-stop case.** `checkStopPrefix + stop.cause.Error()` embeds the wrapper text "loomcli: the push was stopped before it ran: …" from `errPushStopped`.
   - The summary and ledger reason therefore read "its pre-push check stopped it: loomcli: the push was stopped before it ran: origin moved …".
   - Evidence: `run.go` diff line 378 and `prepush.go`'s `fmt.Errorf("%w: %s", errPushStopped, reason)`.

**Tool calls**

1. Read `internal/loomcli/wiring.go` lines 222–245, `internal/battencli/commitstatus.go` lines 165–215, `RestartPusher` and `updateEntry`. My context lacked how `Start`'s callers handle the new `declineStart` errors and whether `updateEntry` creates entries.

I created no throwaway repositories.
