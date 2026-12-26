---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/relay_test.go:169
    summary: "The failure log misstates how a run ended: after a row's own stop() it says the relay returned by itself, and for a run that never started or never returned it prints a nil result as if the relay had returned"
    fix: "All in internal/slackengine/relay_test.go. (1) Add a field `returnedByItself bool` to relayRun, guarded by mu, and reset it to false in start() where r.cancel, r.done and r.err are set. (2) In end(), under mu, read r.cancel and r.done and set r.cancel to nil, so the cleanup's end() after a row's stop() returns early. Before calling cancel(), make a non-blocking receive on done, and on success set returnedByItself to true under mu. (3) Make the cleanup in newRelayRun call r.end() and then, when t.Failed(), r.logRun() with no argument. (4) In logRun, print returnedByItself and r.result() only when hasReturned() is true, otherwise print that no run has returned; print the relay log in both cases. Update logRun's comment to match its new signature. No assertion changes."
---

The diff does both things the record's Idea section asks for.
`RelayDeps.PeerDirs` replaces the sender's own call of `netstate.PeerDirs`, and a failed relay test now logs the relay log, which holds any `bridge-send` line.
The one finding concerns only the text logged for a test that has already failed.

I ran `lym gate test ./internal/slackengine ./internal/slackcli` on this tree: 637 tests passed, 0 failed and 3 were skipped, all in `tier0`.

## Verdicts on the focus directives

- **Root cause.**
  Not a defect.
  The trailer names the hard-wired peer link read, which the diff removes.
  Neither the trailer nor the commit message says that this read caused the failure of 2026-12-16, so nothing contradicts the record's `What was found`.
- **The bridge-send row.**
  It fails when the relay reads any peer link but its own.
  Message 8 to `kiel` is then no longer skipped, `kiel` is not approved, and `hold` calls `ReportMachine`.
  Message 8 is first in the pending list, so that report comes before message 10 is posted.
  The check on `Report` runs after both settles, so it is late enough, and `Report` is the right seam.
  The new row name says what the row checks.
- **`RelayDeps.PeerDirs`.**
  Two places build the struct, `internal/slackcli/wiring.go:383` and `internal/slackengine/relay_test.go:146`, and both set the field.
  The copy at `relay_test.go:519` keeps it.
  Production still reads `netstate.PeerDirs`.
- **The failure logging.**
  It handles a run that never started and several starts without a panic, and it reads the result under the mutex, so a run that did not return causes no race.
  It keeps the text the record asks for.
  F1 names what it reports wrongly.
- **Comments.**
  The changed comments match the code and the comment rules, except `logRun`'s, which F1 covers.

### [LOW] The failure log misstates how a run ended

**Location:** `internal/slackengine/relay_test.go:169`

**Issue:** The cleanup reads `hasReturned()` before its own `end()` and passes the value on as "returned by itself".
A row that called `stop()` (`relay_test.go:719` and `:956`) has already ended its run, so `done` is closed.
A later failure in that row then logs "RunRelay returned by itself: true", which contradicts `logRun`'s own comment.
When no run was started, or `end()` timed out, the line prints "with: <nil>", which reads as a clean return.
The log exists to tell a relay that exited early from a failed bridge round, so a wrong value here misleads the next diagnosis.
The bridge-send row never calls `stop()`, so its own log is wrong only when `end()` times out.

## Rejected

- The `Root-Cause:` trailer names a read that does not explain the 2026-12-16 failure (noted outside their lens by code-affected-set and code-scope): the trailer describes the defect this diff removes and makes no claim about that failure.
- A nil `PeerDirs` would panic in `linkCarriedMachines`: only wrong use reaches it, both constructors set the field, and the code rules ask for no guard against wrong use.
