```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff changes, case by case (lens `code-correctness`).

**List: what I ran**

| Function or branch | Case | Result |
| --- | --- | --- |
| `Confinement.timeLimit` | `checkLimit` 0 | Correct: 2 min |
| `Confinement.timeLimit` | `checkLimit` 200 ms | Correct: 200 ms |
| `Check`, lock wait | lock still held when the limit ends: `(nil, false, nil)` | Correct: matches `ErrCheckTimedOut`, names lock and limit, no start made |
| `Check`, lock wait | lock call fails | Correct: own error, not a timeout |
| `Check`, lock wait | no guarded paths | Correct: no lock taken, start still bounded |
| `Check`, after a timed-out start | `runCheck` errors | Correct: the deferred release frees the lock |
| `runCheck`, deadline branch | start killed at the limit; `Run` gives `signal: killed` | Correct: names limit and time run |
| `runCheck`, deadline branch | deadline passes before `cmd.Start` | Correct match; the text says "ran 0s and was killed" though nothing started, harmless |
| `runCheck`, deadline branch | tenter killed while its child holds the output pipes | Correct: the child gets a parent-death signal and ends its program, so `Run` returns |
| `runCheck`, deadline branch | start ends by itself just before the deadline, which passes before the `switch` | **Wrong**: finding 2 |
| `runCheck`, other branches | exit 0, exit 125, or binary missing, before the deadline | Correct: unchanged |
| `CheckLine` | `exec sleep 60` at 200 ms | Correct: timed out, not refused |
| `CheckSockets` through `runCheck` | socket probe killed at the limit | Error correct; its handling in `checkStart` is **wrong**: finding 1 |
| `checkStart`, new branch | first check timed out, no prime | Correct: names what stopped and the less-busy way forward |
| `checkStart`, new branch | timed out in the prime | Correct: the prime refusal comes first, as documented |
| `checkStart`, new branch | refusal, or binary that cannot run | Correct: separate branches |
| `WithCheckLimit` | zero `Confinement` | Correct: changes a copy |

**Findings**

1. **MEDIUM, `design`, `internal/shuttleengine/tenter.go`, `checkStart`, the error handling after `seams.reachSockets`.**
   - **Summary:** a socket check killed at its limit still gets the wrong way forward.
   - `checkStart` makes a second start through `CheckSockets`, which uses the same `runCheck` and limit. On a timeout it returns `ErrCheckTimedOut`.
   - Only `ErrRefused` is told apart there. A timeout falls to the generic branch: "way forward: fix what the error names, then start it again". Nothing needs fixing; the machine was busy.
   - This is the board entry's second fault, left in the second start. It also makes the new doc sentence false, which says a timed-out check's way forward is a start once the machine is less busy.
   - **Fix:** handle `ErrCheckTimedOut` after `reachSockets` with the same less-busy way forward.
   - **Evidence:** `internal/shuttleengine/tenter.go:191-192` (doc), `:211-213` (the first start's branch) and the `reachSockets` error branches further down `checkStart`; `internal/tenting/sockets.go:104`; `internal/tenting/tenting.go:928-929`.

2. **LOW, `design`, `internal/tenting/tenting.go:928`, `runCheck`.**
   - **Summary:** a start that finished on its own can be reported as killed.
   - The deadline case comes first and reads `ctx.Err()` after `Run` has returned and a log line was written, without looking at `err`.
   - Example: the probe exits 0 at 1m59.999s and the deadline passes during the log call. `err` is nil, yet a passed check returns "was killed at its limit". An exit 125 in that window loses tenter's refusal text the same way.
   - The window is tiny, and the result is a needless failed start with a false message.
   - **Fix:** put the `err == nil` and `ExitCode() > 0` cases before the deadline case. A start killed by a signal has exit code -1, so it still reaches the deadline case.
   - **Evidence:** `internal/tenting/tenting.go:920-937`.

**Tool calls**
1. Grep for death-signal and wait-delay settings in lym's own packages: I needed to know whether a killed tenter leaves a child holding the output pipes. tenter turned out to be an external module.
2. Grep of the tenter v0.10.0 module for how it starts its child: not in the manifest.
3. Read of `supervise_linux.go` and `child_linux.go` in that module: how the child reacts to tenter's death, one process beyond the manifest.

No throwaway repository was created.
