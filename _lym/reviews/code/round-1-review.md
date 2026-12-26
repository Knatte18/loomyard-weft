---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_helpers_test.go:447
    summary: "A pusher killed before the deadline gets only the rest of the running wait to disappear, not its own fixtureProcessPatience, and the cleanup then fails with a false \"still run 10s after they were killed\"."
    fix: "In waitForFixtureProcessesToExit, bound the wait per killed process. (1) Replace `killed := map[int]bool{}` with `killedAt := map[int]time.Time{}`, set to time.Now() at both kills, and test membership with the two-value map read. (2) In the pusher branch delete the `if !time.Now().Before(deadline)` renewal and its two-line comment. (3) In the loop after the deadline check, for a pid already in killedAt, append it to a new `var overdue []int` when time.Since of its kill time is at least fixtureProcessPatience, and continue in either case; kill and log the other pids as now. (4) After that loop: if killedAnother, set `deadline = time.Now().Add(fixtureProcessPatience)` and continue; otherwise, if overdue is not empty, call t.Errorf with the existing message, naming overdue in place of left, and return; otherwise fall through to the next poll. (5) Update the doc comment of waitForFixtureProcessesToExit: every process it kills, a pusher included, has up to fixtureProcessPatience from its own kill to disappear, however short patience is, and the cleanup fails the test when one is still there after that. Do not renew the deadline on every pusher kill instead: that would postpone the kill of the plain processes. The deleted comment's claim that pushers that keep appearing never hold the cleanup open does not carry over as a hard bound; the code before the fix also renews at each pusher kill at or past the deadline, and whether anything outside the temp dirs can keep starting pushers there is unverified. Add no test: the record's added entry says none is owed. Run the existing TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce in tier1."
---

# Code review, round 1

The diff fixes the case the board entry reports.
A plain process killed at the 100 ms deadline now has 10 s to leave `/proc`.
One kill path still lacks its own bound.

### [MEDIUM] A pusher killed before the deadline gets no bound of its own

**Location:** `internal/loomcli/smoke_helpers_test.go:447`

**Issue:** The pusher branch renews the deadline only when the kill falls at or past it.
Take a patience of 100 ms and a pusher first seen and killed at 90 ms.
The deadline stays at 100 ms, so if the pusher is still in `/proc` at the next poll past it, `killedAnother` stays false and line 467 fails the test.
That is some 10 to 30 ms after the kill, but the message says "still run 10s after they were killed".

The Goal asks for the second wait to have its own bound, and the commit message says "After a kill the cleanup now waits up to fixtureProcessPatience, whatever patience the caller passes."
Neither holds on this path.
The missing renewal is older than the diff; the false 10 s at a short patience is new, since the message printed `patience` before.

No caller today pairs a short patience with a pusher.
The callers that pass 10 s reach the defect only when a pusher first appears late in a wait, which is why this is not BLOCKING.
The case is traced from the code, not reproduced.
All three lenses and the handler found it.

## Focus verdicts

1. **Own bound on every kill path:** no.
   - A pusher killed before the deadline: defect, F1.
   - A pusher killed at or past the deadline: gets 10 s.
   - A process killed at the deadline: gets 10 s.
   - A process that appears after a kill: a plain one is killed when that wait ends and gets 10 s; a pusher is killed at once and falls under F1.
2. **Comments and failure message:** they match the code on every path but F1's, and F1's fix covers them.
   The comment of `fixtureProcessPatience` needs no change after that fix.
3. **The test rows and other callers:** not a defect.
   - `APlainProcessAfterItsPatience` still asserts a SIGKILL, and its `sleep 60` cannot end on its own within the longer wait.
   - `APusherAtOnce` and the two fixture callers already pass `fixtureProcessPatience`.
   - The test passed in one tier1 run on this tree, with the plain row at 0.12 s, so the longer bound costs nothing when the process goes at once.
4. **The commit message and trailers:** not a defect of their own.
   - `Root-Cause:` names the defect the diff removes.
   - `Loosened-Check:` names the one test whose limit changes, the old and new limits, and the observation behind it: a process still present 100 ms after its SIGKILL.
     It says openly that the exact time was not measured.
   - The body's "After a kill" is too broad only because of F1, and the fix makes it true.

## Rejected

- The scope lens filed the same defect as class `scope`: merged into F1 as `design`, since the change is incomplete in its logic rather than missing a call site.
- The log line at line 461 prints `patience` for a process that appears after a kill: the diff leaves that line alone, and it was as loose before.
