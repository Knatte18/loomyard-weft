---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: handler
    location: internal/gatefixer/await_test.go:314
    summary: No row pins that a successful poll resets the failure count, the part of the fix that keeps scattered transient failures over a long fixer run from ending it
    fix: "In internal/gatefixer/await_test.go, change pollFailureRows so a row names which reed status reads fail (for example a `failingReads []int` field read by StatusFn, replacing `failingPolls int`). Keep the two existing rows as reads 1-4 failing (want no error, 5 reads) and reads 1-5 failing (want error, 5 reads). Add a row \"ASuccessfulPollResetsTheFailureCount\" with reads 1-4 and 6-9 failing and a wait of 5*time.Second, wanting no error, StatusRunning and 10 reads: the 5th read succeeds before the deadline and resets the count, the 6th-9th fail past it, and the 10th succeeds past the deadline. Unverified: that the new row fails once the `failures = 0` line at await.go:121 is removed; with it removed the 9th read reaches the limit and returns the error, so it should."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatefixer/fixer.go:15
    summary: The Fixer.Await interface doc and the opening line of Await's own doc still say the wait blocks up to wait, while a failing poll now runs past it by up to pollFailureLimit-1 ticks
    fix: "In internal/gatefixer/fixer.go:15, extend the Await line so it says a run of failing polls may carry the wait past wait, by at most pollFailureLimit-1 ticks, before it returns the failure. In internal/gatefixer/await.go:40, change \"Await blocks up to wait\" so it agrees with line 55, e.g. \"Await blocks for about wait\" or name the overrun there. Leave the slice constants' comments (rowgate.go:18, weaverengine/run.go:49, gatecli/detachfixer.go:34) as they are: they describe the slice passed in, and the interface doc states the contract once."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:21
    summary: "The summary's list of callers that get the fix omits webster's fix-verify and fix-plan waits (websterengine.awaitFixerStrand), though it opens with \"every caller gets it\""
    fix: "In _lym/landing/summary.md line 21, replace the enumerated list with the callers named in full: the row-gate wrap, the implementer's verify fixer, webster's fix-verify and fix-plan waits, and the detached gate runner's card fixer; or drop the list and say every cold-fixer wait goes through Await."
---

The diff is one commit, 6345f472d, which makes the change the goal asks for.
`Await` retries a failed `classify` poll on the next tick and returns the failure after `pollFailureLimit` failures in a row.
It leaves the pre-loop spawnedAt parse and engine lookup unretried.
The retry covers each read the goal lists: the reply stat, `TurnEndedAfter` and `StrandLive`.
It also covers the `newestTurnEnd` read in `holdAtUsageLimit`, which the goal's "any failed read along the way" includes.
The `Root-Cause:` trailer names the defect the diff removes.

### [LOW] No test pins the reset of the failure count after a successful poll

**Location:** internal/gatefixer/await_test.go:314
**Issue:** The two `pollFailureRows` pin the limit's off-by-one (four failures keep the fixer running, five return the error) and the deadline-ignoring retry.
With a wait of 0, row 1 reaches its fifth read only because failing polls skip the deadline check.
No row has a success between failures, so dropping `failures = 0` at await.go:121 would pass every test.
That would bring the bug back for a long-running fixer, where five scattered failures would end it.
The summary and commit message both claim the reset.

### [LOW] Await's wait contract still reads "up to wait"

**Location:** internal/gatefixer/fixer.go:15
**Issue:** The interface doc at fixer.go:15 says Await "blocks up to wait".
Await's own doc at await.go:40 says the same, and the line the diff adds at await.go:55 then says a failing poll runs "past the wait if need be".
The two statements in one doc comment disagree.

### [LOW] The change description lists only some of Await's callers

**Location:** _lym/landing/summary.md:21
**Issue:** The list names the row-gate wrap, the implementers' verify fixers and the detached gate fixer.
It leaves out `websterengine.awaitFixerStrand`, which `lym webster fix-verify` and `fix-plan` reach (webstercli/fixverify.go:187, fixplan.go:151).

## Focus verdicts

- Deadline overrun: a failing streak extends one `Await` call by at most `pollFailureLimit-1` ticks plus the time of each failing read.
  `rowWrap.wait` and weaver's `awaitFixer` loop on one-minute slices.
  `lym webster fix-verify` waits a recovery budget of minutes.
  The detached runner checks its context between one-second slices, so a cancel is seen up to about 4s later.
  None of them needs the wait exact, and every caller loops until the fixer is terminal.
  The overrun is needed for the bound to end a fixer, as the inline comment at await.go:106 says; it is not a defect beyond F2's wording.
- Reaching every Await caller matches the goal, which places the defect in `Await`'s `classify`.
- Existing error tests: `errorRows` fail before the loop and still check what their names say.
  Caller tests use fake fixers, and `TestFixVerifyAwait` has no error row and runs on a fake clock.
  No test sleeps on a real clock.
- The two rows pin the limit's off-by-one and the deadline-ignoring retry; the reset is untested (F1).
- Wording: the claim that a read failing for a moment never ends a healthy fixer holds for fewer than five failures in a row.
  The inline comment's reasoning matches the code, and the Root-Cause trailer names the cause.

## Rejected

- Lens code-correctness F1, the detached runner seeing a cancel up to about 4s late: the overrun is the bounded cost the goal's bound requires, since a retry that respected the deadline would restart its count on each one-second slice and never end the fixer. The phase still ends abandoned and the strand is still stopped. The contract wording is kept as F2.
- Lens code-affected-set F1's slice-constant comments (rowgate.go:18, weaverengine/run.go:49, gatecli/detachfixer.go:34) and the `--wait` help text: each describes the slice or budget the caller passes, which is still what it passes; the overrun belongs once in the Await contract, kept as F2.
- Blast radius `gatefixer`: every caller the change reaches waits on a cold fixer through `gatefixer.Await`, so the one word names what breaks if the change is wrong. The `two-way` door holds, because the diff changes no record format, config meaning or outward push.
