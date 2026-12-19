---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/dobbyengine/reexechold.go:22
    summary: A further deploy or one failed stat during a hold zeroes reexecHeldSince, so passes run for one tick and then a fresh five-minute hold starts, which breaks the 'at most' bound doc.go and the change description state.
    fix: "Choose one. (a) The bound runs once per process, from the first replaced reading until the re-exec: in holdsPassesForReexec zero reexecHeldSince only when Deps.BinaryReplaced is nil or reexecFailed is set, and on a false BinaryReplaced reading return false without zeroing it, so a further deploy or a failed stat neither restarts nor reopens the window. The cost is that a binary reverted to its start identity leaves the bound spent, so a later deploy in the same process gets no hold and its re-exec waits for a moment with no pass in flight. (b) Keep the bound per deploy: reword doc.go:50 (drop 'for a fixed bound at most' for 'for a fixed bound after each further deploy'), the reexecHoldBound and holdsPassesForReexec doc comments (reexechold.go:10-12 and 16-17) and the change description's 'The hold now lasts five minutes at most' to say each deploy that lands while a hold stands restarts the bound. Under either choice, add a row to the new passes_test.go subtest where BinaryReplaced returns false for one tick at minute four and true again, and assert the pass count the chosen rule gives."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Why five minutes"
    summary: The Idea asks to measure the hold from the dobby's log over a day of landings before bounding it; the run estimated it from one morning's landing times, since the log had no line for a hold's start.
    fix: "Leave the code in place and defer this to the run's parent, with two choices: accept the morning's estimates as the measurement the Idea asks for, or keep the bound and file a board note to measure the holds over a day from the new log lines once this lands and retune reexecHoldBound from that measurement. Whichever is chosen, add one sentence to the summary's '## Why five minutes' section saying the figures cover one morning, not a day."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/reexechold.go:28
    summary: "The hold's log lines do not show how long each hold stood: the start line still says the hold lasts until the re-exec, the lift line prints the constant bound rather than the time the hold stood, and a hold that ends because the binary reads unchanged logs no line."
    fix: "In holdsPassesForReexec: at line 28 log fmt.Sprintf(\"a replaced lym binary holds every pass until the re-exec, for %s at most\", reexecHoldBound); at line 32 print now.Sub(d.reexecHeldSince).Round(time.Second) in place of reexecHoldBound; and in the branch at line 22, when BinaryReplaced read false while reexecHeldSince is set and d.passesHeld is true, log one line such as fmt.Sprintf(\"the hold for the re-exec ended after %s: the lym binary reads unchanged\", now.Sub(d.reexecHeldSince).Round(time.Second)) before zeroing it. If F1 takes choice (a), log that line where the false reading returns instead. Then fix the doc comment at reexechold.go:20 so it names the lines the code now writes."
---

### [MEDIUM] A further deploy restarts the bound, so the hold can outlast it

**Location:** `internal/dobbyengine/reexechold.go:22`

**Issue:** `selfexec`'s `changedTwice` returns false the first time it sees a new identity, and also on any stat error.
So a second deploy during a hold, or a stat that fails while the binary is being rewritten, makes `Replaced` read false for one tick.
`holdsPassesForReexec` then zeroes `reexecHeldSince` and returns false, so passes start on that tick.
On the next tick it starts a fresh hold with a new start line.
A deploy at minute four holds the passes for about nine minutes in total, with a one-tick gap.
The log shows two start lines and no lift line.
`doc.go:50` says "for a fixed bound at most", and the change description says "The hold now lasts five minutes at most".
A deploy follows every landing, so back-to-back landings make this the common case.
Whether the bound counts once per process or once per deploy is a choice the record does not settle, so this goes to the parent.

### [MEDIUM] The measurement the Idea asks for was estimated, not taken from the log over a day

**Location:** `_lym/landing/summary.md`, `## Why five minutes`

**Issue:** The record's Idea says to measure how long the hold stands after a deploy, from the dobby's log, over a day of landings, and to bound the hold only if it costs runs real time.
The summary takes the morning of 2026-12-19 and measures from landing times on main to the re-exec lines.
It reads one deploy's binary timestamp, and it calls the figures estimates.
The five-minute value rests on three long holds from that morning.
The summary is open about the method, but the measurement is not the one the Idea names, and only the parent can accept it or ask for a day's data from the new log lines.

### [LOW] The hold's log lines do not let its standing time be read

**Location:** `internal/dobbyengine/reexechold.go:28`

**Issue:** The doc comment at `reexechold.go:20` says the log shows how long each hold stood, and the Idea's measurement depends on that.
- The start line at :28 still reads "a replaced lym binary holds every pass until the re-exec", which the bound makes false.
- The lift line at :32 prints `reexecHoldBound`, not the time the hold stood, which runs up to a tick past the bound.
- A hold that ends because the binary reads unchanged writes no line, so it leaves a start with no end.

The code-affected-set lens raised the start-line wording too; it is merged here.

## Rejected

- The re-exec can be put off indefinitely on a busy hub once the hold lifts (code-correctness F3): the Idea asks for exactly this, re-exec at the next moment with no pass in flight, and the code and comments say so.
- `selfexec.Replaced` logs at Info on every true reading (code-correctness F4): that code is unchanged and outside the diff, and it logged every tick of a replaced binary before this change too.
