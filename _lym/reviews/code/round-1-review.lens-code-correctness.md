```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff to `waitForFixtureProcessesToExit`.

**Branches and cases run** (`internal/loomcli/smoke_helpers_test.go`)

| Branch | Case | Result |
|---|---|---|
| Nothing left (`left` empty) | no process under root, any patience | Correct: returns on the first scan. |
| Pusher kill at or past the deadline (new `Add(fixtureProcessPatience)`) | patience 100 ms, pusher first seen at 110 ms | Correct: deadline becomes 10.11 s, the pusher is already in `killed`, and the loop continues. |
| Pusher kill before the deadline (no renewal) | patience 100 ms, pusher killed at 90 ms, still in `/proc` at 110 ms | **Wrong: see F1.** |
| Same branch, after an earlier kill | plain process killed at 100 ms, so deadline 10.1 s; a pusher appears and is killed at 10.09 s, still present at 10.11 s | **Wrong: see F1.** |
| Same branch, zero patience | patience 0, pusher present at the first scan | Correct: now is not before the deadline, so it is renewed to 10 s. |
| Plain process kill at the deadline (new `Add(fixtureProcessPatience)`) | patience 100 ms, `sleep 60` killed at 100 ms, gone from `/proc` at 400 ms | Correct: passes, where the base failed at about 200 ms. |
| Same branch, a process that appears after a kill | A killed at 100 ms, B appears at 1 s | Correct: B is killed at 10.1 s and gets 10 s of its own. |
| Failure branch (`!killedAnother`) | plain process killed at 100 ms and never gone | Correct: fails at 10.1 s, and the message's 10 s is true. |
| Failure branch, reached through a pusher killed before the deadline | as the third row | **Wrong duration in the message: see F1.** |
| `ProcArgv` fails | process exits between the scan and the read | Correct: `ok` is false, so the pusher branch is skipped. At the deadline it is logged with nil argv, and the next scan finds it gone. |
| `KillPID` fails | process already gone, or kill refused | Error discarded, as at the base. A gone process leaves on the next scan, and one that cannot be killed fails the test after the wait. Not a finding on this diff. |

**Findings**

F1
- **Severity:** MEDIUM
- **Class:** design
- **Location:** `internal/loomcli/smoke_helpers_test.go:447`
- **Summary:** A pusher killed before the deadline does not get its own bound to disappear. It gets only what is left of the current wait, and the cleanup then fails with a false "still run 10s after they were killed".
- **Evidence:**
  - Lines 447-449 renew the deadline only when `!time.Now().Before(deadline)`. A pusher killed at 90 ms of a 100 ms patience therefore reaches the `!killedAnother` branch (lines 466-468) about 10 to 30 ms after its kill.
  - The base had the same missing renewal. The diff newly makes the message at line 467 wrong, since it now prints the constant 10 s whatever time passed. It also makes the doc comment at line 420, "From that kill on it waits up to fixtureProcessPatience", untrue for this path if "that kill" is read to cover pushers.
- **Reach today:**
  - The one caller with a short patience, the `APlainProcessAfterItsPatience` row, starts no pusher.
  - The callers that pass 10 s hit it only when a pusher first appears in the last moments of a wait. That is why this is not BLOCKING.
- **Fix direction:**
  - Record each kill's time, making `killed` a `map[int]time.Time`.
  - In the `!killedAnother` branch, take the earliest kill time among `left`. If `fixtureProcessPatience` has not passed since it, set `deadline` to that time plus `fixtureProcessPatience` and continue; otherwise fail as now.
  - The renewal inside the pusher branch then becomes unnecessary, provided a pusher killed at the deadline goes through the same check.
  - Renewing the deadline on every pusher kill is not a sound alternative: it would postpone the kill of plain processes, and pushers that keep appearing could hold the cleanup open.

No other finding from this lens.

**Tool calls:** none. **Throwaway repositories:** none.
