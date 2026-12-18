---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: "internal/shuttleengine/apierrorretry.go#boundAPIErrorStall"
    summary: The range's one commit fixes a defect, a usage-limit stall that stood until the run deadline, yet carries no Root-Cause trailer, which the rubric requires for a bug fix judged against a decision record alone.
    fix: "Add a new commit to the branch (git commit --allow-empty, never --amend) whose message carries a trailer line such as `Root-Cause: boundAPIErrorStall left an API-error turn end the usage limit caused standing, and the event parser yields no held turn end from a StopFailure line, so no path asked the account switch or began the usage-limit wait for it.` No code changes."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/apierrorretry.go:70
    summary: "The stallResentAt comment lists what ends a stall and clears its re-send (a turn end that is no API error, a session start, a late API error) but not the account switch taking the stall's usage limit, which takeAPIErrorLimit now clears it on."
    fix: "In the apiErrorWatch.stallResentAt comment (apierrorretry.go:68-73), after the line `// A turn end that is no API error, or a session start, ends the stall and clears it.`, add the line `// So does an account switch that takes the stall's usage limit.`"
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/accountrelaunch.go:146
    summary: "The switchAccountAtLimit doc comment still says it handles the usage limit that ended a held turn, but takeAPIErrorLimit now passes it an API-error stall's turn end, for which the event parser yields no held turn end."
    fix: "Change the first line of the switchAccountAtLimit doc comment (accountrelaunch.go:146) to `// switchAccountAtLimit gives the usage limit that ended a held turn, or a turn the API-error watch reads as stalled, to the engine's account switch.`"
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/apierrorretry.go:19
    summary: The apiErrorRetryBackoff doc names its role as the back-off and as the settle for a re-sent turn's new failure, but not its new use as the time a run with no APIErrorRetries first reads a stall's usage limit.
    fix: "Change the line at apierrorretry.go:19 to `// It is also how long an API-error turn end, or a re-sent turn's new failure, stands before a run with no APIErrorRetries acts on it.`"
---

The diff makes the change the goal asks for.
An API-error turn end that the usage limit caused, in a run with no `APIErrorRetries`, now goes to `switchAccountAtLimit` through `takeAPIErrorLimit`.
At the reset it is held and sent again once, or it is relaunched under another account, as a held turn end's limit already is.
Every focus question was settled, and none turned up a defect:

- **Watch state after `limitWaits`.** `switchAccountAtLimit` raises `handledOffset` and clears `pending` with one fewer error. On the next tick `retryAPIError` moves its cursor past the turn end and returns early, so nothing counts or handles it a second time. `advanceUsageLimitWait` re-sends once.
- **Ordering in `boundAPIErrorStall`.** A stall with no limit keeps the old cases, the new failure of a re-sent turn included. `limitRead` is reset at every new API-error turn end (`apierrorretry.go:156`), and the whole watch is rebuilt at Wait entry and by `reseedAfterRelaunch`.
- **The synthetic `heldTurnEnd`.** Only `raw` and `offset` are read on this path. The decrement guard holds on the `limitWaits` path. The finished and `limitSwitched` paths never reach it, since `reseedAfterRelaunch` rebuilds the watch.
- **A limit no switch takes.** It leaves `limited` and `limitRead` true, so every later tick returns at `case watch.limited` with no re-send and no end, and the switch is asked only once.
- **Tests.** The new `signalOnly` row reaches the switch only through the new path. It asserts one resume line at the settle plus the reset, one switch ask and one ended wait. The renamed rows run on `sessionFakeEngine`, which has no `AccountSwitcher`, so their new names are accurate.
- **Docs.** `docs/overview.md`, `doc.go`, the file header, the study's preamble and its index entry match the code and stay within the goal.
- **The change description.** Its claims hold: the hold's offset feeds `turnStartRead` (`wait.go:1040`), and observePause excludes the wait. Its `two-way` door is right, since no record format or setting meaning changes.

### [LOW] Missing Root-Cause trailer on a bug-fix commit

**Location:** `internal/shuttleengine/apierrorretry.go#boundAPIErrorStall`
**Issue:** The goal describes a defect: the session stands until the run deadline, and nothing gives it the resume line at the reset. Commit `0a40f7e4` fixes it but carries no `Root-Cause:` trailer, which the rubric's "Root cause of a bug fix" bullet asks for.

### [LOW] stallResentAt comment omits the switch clearing the re-send

**Location:** `internal/shuttleengine/apierrorretry.go:70`
**Issue:** The comment lists what ends a stall and clears its re-send. `takeAPIErrorLimit` (`apierrorretry.go:284,287`) now also clears it when the account switch takes the limit, so the list is incomplete.

### [NIT] switchAccountAtLimit doc names only a held turn

**Location:** `internal/shuttleengine/accountrelaunch.go:146`
**Issue:** The doc comment says the function takes the limit that ended a held turn. The diff adds a caller that passes the API-error watch's stalled turn end. Only the inline comment at lines 166-167 was updated.

### [NIT] apiErrorRetryBackoff doc omits its new role

**Location:** `internal/shuttleengine/apierrorretry.go:19`
**Issue:** `boundAPIErrorStall` now first reads a stall's usage limit once the stall has stood for `apiErrorRetryBackoff` (`apierrorretry.go:227`). The constant's doc does not name that use.

## Rejected

- The `limitSwitched` path and a limit that lands late with a switch are untested from the API-error stall. Under the test-economy rule a missing test for one case is no finding, unless that case broke before or guards something critical. Neither case did.
- `docs/research/README.md` says such a run waits out the limit and leaves out the relaunch branch. The sentence is a summary of the study's outcome, and the overview and package doc state both branches.
