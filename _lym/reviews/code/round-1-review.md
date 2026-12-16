---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/area-trial-lyt-steps-4-7.md:9
    summary: "The diff acts on this study's finding about the 30 s check limit, but neither the report's preamble nor its index entry is updated, which PATTERN-research-preamble requires in the same change"
    fix: "In docs/research/area-trial-lyt-steps-4-7.md keep `status: open` and replace the outcome text `open; nothing has yet acted on the study.` with `open; the tenter start check's limit is raised from 30 s to two minutes, and a check its limit ends says so instead of blaming the lym binary; nothing has yet acted on the other findings.` Leave the rest of the report as it is. In docs/research/README.md line 378, the Outcome of the area-trial-lyt-steps-4-7 entry, keep the text opening with `open` and add the same two facts to its end."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#checkStart
    summary: "A socket check its time limit ends gets the way forward `fix what the error names, then start it again`, though nothing needs fixing, and this contradicts the doc sentence the diff adds to checkStart"
    fix: "In checkStart, after the `errors.Is(err, tenting.ErrRefused)` branch that follows `seams.reachSockets` and before the generic `err != nil` branch, add a branch on `errors.Is(err, tenting.ErrCheckTimedOut)` returning `fmt.Errorf(\"shuttle: check which sockets a start under %s reaches: %w, so %s; way forward: start it again once the machine is less busy\", tenting.Program, err, stopped)`. In internal/tenting/sockets.go add to the doc comment of CheckSockets the sentence `A start its time limit ends is an error that matches ErrCheckTimedOut.`"
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/redfirstcheckout.go#checkoutReachRefusal
    summary: "A timed-out check of the base's checkout is reported as a missing grant, with a way forward to widen the tenter policy or turn tenting off"
    fix: "In checkoutReachRefusal, after wayForward is chosen from confinement.ConfigDir, add `if errors.Is(err, tenting.ErrCheckTimedOut) { wayForward = \"wait until the machine is less busy\" }`. The message's existing tail `, then re-run the same command` completes it. The file already imports errors and tenting."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/hostgit.go#openHostGitAt
    summary: "A timed-out host git check reaches lym webster reset with no way forward, which PATTERN-refusal-way-forward asks of every refusal a webster verb reaches"
    fix: "In openHostGitAt, after the `errors.Is(err, tenting.ErrRefused)` block that follows CheckLine and before the `err != nil` return, add `if errors.Is(err, tenting.ErrCheckTimedOut) { err = fmt.Errorf(\"fabricengine: check the host git start, with nothing changed: %w; way forward: run the same command again once the machine is less busy\", err) }`. The file already uses errors, fmt and tenting."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#runCheck
    summary: "runCheck tests the context's deadline before the start's own result, so a start that ended by itself as the deadline passed is reported as killed at its limit"
    fix: "In runCheck's switch, move the `errors.Is(ctx.Err(), context.DeadlineExceeded)` case, with its comment, below the `err == nil` case and the `errors.As(err, &exitErr) && exitErr.ExitCode() > 0` case. A start killed by a signal has ExitCode -1, so it still reaches the deadline case."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/llm-code-run-unconfined.md:31
    summary: "The study's outcome and its index entry still give the check's timeout as 30 s, which the diff changes to two minutes"
    fix: "In docs/research/llm-code-run-unconfined.md line 31 and docs/research/README.md line 396, replace `against the check's 30 s timeout` with `far under the check's time limit`. The measured 0.14 to 0.17 s stays."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:22
    summary: "The change description gives probe lengths nothing measured: `a probe of up to a minute`, and a probe that `ran up to about 30 s`, where the killed runs' full length is unknown"
    fix: "In _lym/landing/summary.md replace `A retry would have repeated a probe of up to a minute on the machine already too busy to finish it.` with `A retry would have repeated the probe on the machine already too busy to finish it.` In the second sentence of the opening, replace `that probe ran up to about 30 s, and` with `that probe took 17 s and 27 s in the runs that passed, and in the others`, so the sentence goes on with runCheck killing it at its 30 s limit."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The blast radius `shuttle` names less than the diff can break, since the changed check also guards host git resets and merges and the gate's red-first checkout"
    fix: "In the Merge danger section of _lym/landing/summary.md change the line to `**Blast radius:** tenting`, the one word for the module whose check every one of these callers runs."
---

The change does what the board entry asks on the main path.
The limit has room, and a check ended by its deadline names the limit and the time it ran.
A launch gets a way forward that fits.
It blocks on one repository rule: the study that reported this fault is not updated.
The same wrong or missing advice also remains at three other callers of the check.

I ran `lym gate test` on both changed packages at tier0 and on `./internal/tenting` at tier1.
Neither run had a failure.

### [BLOCKING] The study that reported this fault is not updated

**Location:** `docs/research/area-trial-lyt-steps-4-7.md:9`, `docs/research/README.md:378`
**Issue:** The study lists "The tenter start check's 30 s limit is too short on a loaded machine" among its findings, filed as this task.
Its preamble still says "nothing has yet acted on the study", and the index entry does not mention the fix.
`PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".

### [MEDIUM] A timed-out socket check gets the wrong way forward

**Location:** `internal/shuttleengine/tenter.go`, `checkStart`, after `seams.reachSockets`
**Issue:** `checkStart` makes a second start through `CheckSockets`, which runs through `runCheck` under the same limit.
Its timeout matches `ErrCheckTimedOut` but falls to the generic branch, "fix what the error names, then start it again".
The doc comment the diff adds says a check its limit ended has a start on a less busy machine as its way forward.
`CheckSockets`' own doc comment does not name the new error.
Two lenses raised this.

### [MEDIUM] The red-first checkout reads a timeout as a missing grant

**Location:** `internal/gatecli/redfirstcheckout.go`, `checkoutReachRefusal`
**Issue:** Every `CheckLine` error gets the way forward to grant the root in the hub's policy, or to turn tenting off.
On a timeout that is the board entry's second fault at another caller, and it steers the reader to widen the policy.

### [MEDIUM] A timed-out host git check names no way forward

**Location:** `internal/fabricengine/hostgit.go`, `openHostGitAt`
**Issue:** `openHostGitAt` adds a way forward for `ErrRefused` alone, and `internal/webstercli/reset.go:129` prints the error unchanged.
`PATTERN-refusal-way-forward` binds the webster verbs.
I hold this at MEDIUM, not BLOCKING, because the clause was missing before the diff too:
the old `signal: killed` error reached the verb just as bare.

### [LOW] A start that ended by itself can be reported as killed

**Location:** `internal/tenting/tenting.go`, `runCheck`
**Issue:** The deadline case comes first and reads the context after `cmd.Run` has returned and a log line was written.
A start that exits 0, or that tenter refuses, just before the deadline then loses its own result.
The window is tiny, and reordering the cases closes it.

### [LOW] A study still gives the check's timeout as 30 s

**Location:** `docs/research/llm-code-run-unconfined.md:31`, `docs/research/README.md:396`
**Issue:** Both compare a measured walk with "the check's 30 s timeout", which the diff makes two minutes.
The measurement itself stands.

### [LOW] The change description gives probe lengths nothing measured

**Location:** `_lym/landing/summary.md`
**Issue:** The board entry records passes at 17 s and 27 s, and kills at the limit.
No run shows a probe of up to a minute, and the killed runs do not show how long the probe would have taken.

### [LOW] The blast radius is too narrow

**Location:** `_lym/landing/summary.md`, `## Merge danger`
**Issue:** The changed limit and error also reach `openHostGitAt`, used by resets and host merges, and the gate's red-first checkout.
`shuttle` does not cover those callers.

## Rejected

- Lens code-affected-set, finding 4, the probe-lock wait against `PATTERN-daemon-wakeups`: the pattern defines an unbounded wait as one that "has no deadline of its own", and this wait has one. The constant cap was there before the diff, and the board entry asks for the larger limit.
- Lens code-affected-set, finding 7, a longer hold of reed's lock during a revival: the lens itself calls it a consequence of the limit the board entry licenses, and it names no defect to fix.
