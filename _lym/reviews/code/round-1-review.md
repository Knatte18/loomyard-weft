---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/kwinplace/flow.go:168
    summary: The waiting line logs until as the 180-second parent deadline, but for a parent with no entry the wait gives up at the 10-second absent bound, so the trace names the wrong end in the case the fix targets.
    fix: "In placeWindow, add the absent bound to the Info line `kwinplace: waiting for the parent window's place`: append the pair `\"absent_wait\", f.parentAbsentWait` after `\"until\", parentDeadline`, so the trace shows both ends of the wait. No test asserts the until field, so no test changes."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/parentwait.go:51
    summary: A parent entry that showed up and then left the places file (dropped, or the file unreadable or undecodable so ReadPlaces reads it as empty) after the absent bound ends the wait with the false reason that no window was recorded.
    fix: "In awaitParent, reword the absent-bound reason to one that holds whether or not an entry was ever seen: `fmt.Errorf(\"the places file held no entry of %q %s after the wait began\", parent, f.parentAbsentWait)`. Update the `NoParentEntry` row of TestFlow_PlaceLogsWhyItGaveUpOnTheParent in internal/kwinplace/flow_test.go to want `the places file held no entry of \\\"t9\\\" 10s after the wait began`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow.go:164
    summary: "The added clause `parentDeadline.IsZero() || f.now().Before(parentDeadline)` is reachable only when real time passes the deadline between placeLocked's check and the loop's top, and no test drives it; after a give-up placeLocked never asks to wait again, so the clause guards nothing else."
    fix: "Change the condition at internal/kwinplace/flow.go:164 back to `if needsAnchor {`. In the race it guarded, awaitParent then returns at once through its own `remaining <= 0` check with the parent-bound reason, the give-up line is logged once and the deadline moves to now, so placeLocked falls back. Keep the comment line `A wait that gives up moves the bound to its end, so the placement anchors without waiting again.`: it stays true through placeLocked's deadline check at flow.go:264. NoParentEntryFallsBackWithinTheAbsentBound and EveryReturnSharesOneParentBound keep pinning the no-second-wait behaviour."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/kwinplace/flow_test.go:24
    summary: "No test pins that a context ending during the parent wait logs no give-up line (the `ctx.Err() == nil` term at flow.go:170): the cancel test checks no logs and the log test never cancels."
    fix: "In TestFlow_PlaceLogsWhyItGaveUpOnTheParent, after the table loop, add a subtest `ACancelLogsNoGiveUp`: call logcapture.CaptureVerbose(t), build newFlowHarness(t), call h.reopen(parentName, 9), make ctx and cancel with context.WithCancel(context.Background()), set h.onSleep = func(int) { cancel() }, call h.flow.Place(ctx, h.req) and require errors.Is(err, context.Canceled), then assert the captured logs do not hold `kwinplace: gave up waiting for the parent window's place`."
---

### [LOW] The waiting line names the parent deadline, not the absent bound

**Location:** `internal/kwinplace/flow.go:168`
**Issue:** `placeWindow` logs `until` as `parentDeadline`, which is 180 s ahead.
For a parent with no entry, `awaitParent` caps every sleep at `absentDeadline` and gives up 10 s in (`parentwait.go:33`, `48-54`).
The trace line therefore states an end the wait never reaches in exactly the case the fix is for.

### [LOW] The absent-bound reason is false when an entry came and went

**Location:** `internal/kwinplace/parentwait.go:51`
**Issue:** `absentDeadline` is counted from the call, and the check reads `found` from the latest read only (`parentwait.go:33`, `37`, `48`).
An entry that showed up and then left after 10 s ends the wait at once with "no window of %q was recorded".
That claim is untrue, because an entry was recorded.
The entry can leave through `updatePlaces` dropping it, or through `ReadPlaces` reading an unreadable or undecodable file as empty (`places.go:63-72`).

### [LOW] The added deadline clause in the wait guard is dead outside a race and untested

**Location:** `internal/kwinplace/flow.go:164`
**Issue:** After a give-up, `parentDeadline` is now, and `placeLocked` returns `waitAgain` only while `f.now().Before(parentDeadline)` (`flow.go:264`).
The loop therefore never comes back to the top after a give-up.
The clause matters only when real time crosses the deadline between that check and the loop's top.
The fake clock cannot cross it there, so no test reaches the clause.
Without the clause, `awaitParent` handles that race through its own `remaining <= 0` return and logs a true reason.

### [LOW] Nothing pins the absence of a give-up line on cancel

**Location:** `internal/kwinplace/flow_test.go:24`
**Issue:** The `ctx.Err() == nil` term at `flow.go:170` keeps a cancel from logging a misleading give-up line and from moving the deadline.
`ACancelDuringAWaitSettlesAndSkipsTheCommand` (`flow_test.go:504-521`) checks the error and side effects but never the logs.
`TestFlow_PlaceLogsWhyItGaveUpOnTheParent` never cancels.
Dropping the term breaks no test.

## Holistic review against the board entry

Every focus question was driven, and none was departed from.

- **Root cause.**
  The placement child's trace, `_bolt/.lym/logs/trace-20261129T101933Z-edde73ed63ec940c-3969467.log` (pid 3969467, window pid 3969466), opens at 11:19:33.
  That is 181 s after the 11:16:32 spawn, and its first lines are the window command's.
  The window wait would have returned "did not appear" within 10 s, and the `place-window` caller logs that at Warn.
  The trace has no such line, so the query did see the window, and the entry's other candidate, a Konsole pid that never matches, is ruled out.
  Under `next`, a task window with no home needs an anchor.
  Its parent is the prime (`placewindowchild.go:150-152`), and `places.json` today holds no entry of the prime.
  So the 180 s parent wait on an entry that never comes is the cause.
  The `Root-Cause:` trailer names that defect, and the diff removes it.
- **Bounds and reasons.**
  The window wait, the parent wait, the lock budget, the script lock and the context each end within a limit.
  The window, lock and script-lock paths return an error that `placeHandedWindow` logs at Warn (`placewindowchild.go:113-114`).
  A parent give-up logs its reason and still places the window; a cancel logs nothing misleading.
  F1 and F2 cover the remaining wording gaps.
- **Loop behaviour.**
  The lens verdicts hold: no path loops again, and the case where `needsAnchor` first turns true under the lock still waits.
  The case where `awaitParent` returns nil with the anchor unknown is ruled out: a settled entry with no desktop anchors as a fallback, because `Anchor` returns known.
  F3 covers the one dead clause.
- **Late, vanishing and unreadable entries.**
  A parent recorded late within 10 s is waited for (pinned by `AParentRecordedLateIsWaitedForPastTheAbsentBound`).
  A parent window opened through lym records its entry first thing in its own `Place` (`flow.go:132`), well within 10 s of its spawn.
  F2 covers the vanishing and unreadable cases.
- **Tests.**
  Everything the removed `NoParentEntryFallsBackToTheCurrentDesktop` asserted still holds in the replacing rows.
  `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` duplicates no other test.
  Its substring checks pin that the reason reaches the log, which is the behaviour the board entry asks for, so it is not a defect.
- **Claims.**
  The summary's trace timing matches the trace file above; the board's "trace held only the spawn line" refers to the opener's trace, not the child's.
  "No placement ever records a hand-opened prime window" agrees with `RecordOpen` being called only from a placement.
  "Each of its waits already has its own limit" agrees with the bounds read in `flow.go`.
  The merge-base claim concerns behaviour: there, the same scenario waits the 180 s bound.
  Door `two-way` and blast radius `kwinplace` stand: the diff changes no record format, no config meaning, and nothing outward.
  No repository doc outside the package describes the parent wait.

## Rejected

- Asserting log prose in `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` as a wording test: the board entry asks for a logged reason, and the assertions check that it is logged, not the rendering of a human-only document.
