---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `watchBoard` handles an event no sooner than a second after the previous wake began; `PATTERN-daemon-wakeups` says so; a new row pins the floor.
- F2: an action advances a form's revision only when it succeeded and the form was current.
- F3: the spawned server's stdout goes to the log too; the timeout refusal says to read the log first.
- F4: the write answer carries `warning`; the page shows it after an edit and a promote.
- F5: `board.html` is pinned to LF.
- F6, F7, F16: new assertions and rows in `TestServer`; the fixture gained a project.
- F8: the fake clock records the asked duration; a new subtest pins the back-off and reset.
- F9: the cap choice is `openerCap`, tested; the orch row and the registration and log-line assertions are added.
- F10: a create of a kind other than task or note is refused.
- F11: the long-poll bound is 50 seconds.
- F12: a write is sent once; a lost answer is reported on the form, or beside the entry for an action.
- F13: `open` starts a server when the lock holder exits before answering.
- F14: the sparing comments, the exported function's doc included, say the board page server is ended.
- F15: the wrong-token probe and the lock-wait subtest are added.
- F17: an untyped note, an absent dependency and a beam with an unreadable anchor are covered.
  The unverified fact is settled: an invalid anchor marker, written from the content hook's hub call, makes `lymcwd.NamedWorktree` fail while the beam stays listed.
  The README sets an absent slug as code, so that row has its own expected After cell.

## Outside the findings

The run fixture's 10ms `LockWait` made `TestRun/IdleExit` fail once with "another board server holds this hub's lock" on its own fresh directory.
The fixture now waits up to a minute, and the held-lock refusal case keeps 10ms.
The `Loosened-Check` trailer is in an empty follow-up commit.

## Verification

Tier0 passes for `internal/boardserve`, `internal/boardcli`, `internal/boardengine`, `internal/runproc` and `cmd/lym`.
In tier1, `TestBoardServeScenario` and the new `TestRegenerateHubWorkspace` subtest pass; the rest of tier1 was not run.
The page's JavaScript changes (F2, the page side of F4, F12) were not executed: no test run drives a browser.

## Disputed

None.

## Deferred

None.

## Rulings

None.
