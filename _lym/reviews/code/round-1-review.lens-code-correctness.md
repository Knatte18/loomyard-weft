```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes with a concrete input.

**Cases run**
- `settlerRefusal`, marker read fails: refuses with the retry way forward and records nothing, because it runs before `record`. Correct. The marker is written without an atomic rename (`loomengine/arbiter.go:303`), so a torn read is transient and retrying works.
- `settlerRefusal`, arbiter caller and marker absent or past its deadline: refused, says to hand on. Correct.
- `settlerRefusal`, other caller and marker before its deadline: refused, names the attempt and deadline. Correct.
- `settlerRefusal`, arbiter caller and marker held: admitted. Correct, but see F4.
- `settlerRefusal`, other caller and marker absent: admitted. Correct.
- Marker with a zero deadline: `time.Now().Before(zero)` is false, so nothing is held. Correct, and a stale marker never locks the stop for good.
- Two callers at once: the check and the act are not atomic. The hold can start or end between one caller's check and its `record`. A double record is still prevented by `record`'s `ErrCirclingDecided`. This is the pre-existing guard; the new code does not close the window itself (see F2).
- `finalizeCirclingVerb`: unaffected, since the check sits after the Bouncer branch. Correct.
- `runArbiterStrand` extracted from `decision.go`: behaves the same as the old inline closure. Correct for `decision add`. The geometry error is swallowed (F3).
- `preRun`, `LYM_STRAND_NAME` unset: `arbiterCaller` is false. Correct.
- `evaluateGate`, closure returns an error: `endGateHold` runs before the error check. Correct.
- `evaluateGate`, closure panics or the process is killed: the file stays, but its pid is dead, so it holds nothing. Correct, apart from pid reuse (F5).
- `evaluateGate`, closure returns `Pending` or `Passed`: the hold ends before the pending send or re-prompt, which go through `run.newSendContext` and not `Runner.Send`. Correct.
- Gate fixer: it runs inside the closure through `gatefixer.WrapRowGate` (`loomcli/gatefixer.go:225`). It answers through a reply file and never mails the writer, so the hold cannot deadlock it. Correct.
- Creel during the hold:
  - `Idle` reads not idle with no stall.
  - A held `Send` maps to `ErrBusy`.
  - Injects are requeued (`deliver.go:435`).
  - Notices are released unread (`deliver.go:458`).
  - Mail is held, not dropped. Correct.
- `Send` to a strand with no run record: the hold is not consulted, since there is no run directory. Correct.
- `SessionIdle` with `findErr != nil`: the hold is skipped. Correct.
- `Wait` on entry: `endGateHold` removes a leftover file whatever pid it names. Correct for a crash.
- Hold window: `Send` reads the hold once, before its idle wait and paste. `evaluateGate` writes it after the boundary idle check and re-checks nothing (F1).

**Findings**

F1. MEDIUM, design, `internal/shuttleengine/run.go:1515` and `internal/shuttleengine/wait.go:1931`
The gate hold is a check-then-act. `Runner.Send` reads `gateHolds` before `sendVerified`'s idle wait and paste. `evaluateGate` writes the hold after the boundary's idle check and does not re-check that the writer stayed idle. Creel can read no hold, the gate can start, and the line is then typed: a writer turn starts beside the closure and its gate fixer. This is the overlap the task asks to stop. Two fixes would close it:
- re-read the hold inside the verified send, right before it pastes;
- after `beginGateHold`, confirm the writer pane is still idle (or no turn start was written) before running the closure.

Evidence: `run.go:1515-1521`, `wait.go:1930-1935`, `replyhold.go` `releaseReplyHold` (`boundaryIdle`, then `handleGatedBoundary`).

F2. LOW, design, `internal/shedarbiter/call.go:345`
The arbiter's hold starts only when `recordStartedArbiter` writes the marker, after the arbiter strand has started. In the window before that, the parent is admitted while the arbiter is already judging the stop. The arbiter's later call then meets `ErrCirclingDecided`, and it hands on over a stop that is already decided. There is no double record, but "refused while the other holds the stop" does not cover spawn time. Evidence: `call.go:340-347`, `circling.go` `settlerRefusal`.

F3. LOW, design, `internal/loomcli/decision.go:1781-1784`
`runArbiterStrand` swallows a `hubgeom.ReedGeometry` error as "not the arbiter". In `circling`, a geometry read failure in the arbiter's own call then refuses the arbiter with "the run's arbiter holds the stop … wait for the arbiter's verdict". That misreports the caller to itself, and the arbiter hands on a stop it holds. Evidence: `decision.go:1779-1786`, `circling.go:107` and `:85-86`.

F4. LOW, design, `internal/loomcli/circling.go:83-86`
The arbiter-caller check matches any arbiter strand name of the run and never compares it with `marker.StrandGUID` or `marker.Attempt`. A strand from an earlier attempt that is still alive passes admission while a later attempt holds the stop. Evidence: `circling.go:78-89`, `loomengine/arbiter.go:265-269`.

F5. LOW, design, `internal/shuttleengine/gatehold.go:115-122`
The hold is checked only by pid liveness. If a driver crashes during an entry and its pid is reused, the writer reads busy and its mail is held until the next `Wait` on that run. Nothing else clears the file. Evidence: `gatehold.go:120-121`, `wait.go:303`.

I created no throwaway repository.

Tool calls:
1. Grepped `internal/gatefixer` and `loomcli/gatefixer.go` for reply and parent paths, to check whether the fixer mails the writer (deadlock risk). The context only showed the wrapper.
2. Read `orchengine/pause.go:185-230`, `creelengine/deliver.go:415-470` and a stencil grep. The context lacked how creel requeues held injects and notices, and which `SessionIdle` caller probes which strand.
3. Read `loomengine/arbiter.go` `writeArbiterJSON` and `loomcli/resume.go:170-200`, to check whether the marker write is atomic and whether resume's busy path reaches a held writer. Neither was in context.
