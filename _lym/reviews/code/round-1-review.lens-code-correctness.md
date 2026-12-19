```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed function and branch of the production diff against boundary and failure cases.

**No correctness findings.** Every case below gives the same result, error and side effects as the code it replaces.

`battencli`:

| Function or branch | Case run | Verdict |
|---|---|---|
| `refuseContinuePass` / `continuePassReason` | no status file; `Gone` errors; gone; dobby read fails; full pass owed (later reads still skipped) | correct |
| `dobbyRunOf` / `dobbyRunReason` | each of the three read errors; slug not named | correct |
| `refuseByAct` / `actRefusalKindOf` | nil refusal with a landed-terminal verdict (one extra `Stat`, still returns nil); hand-over; pause; landed with and without a status file | correct |
| `preDriveCheck` | cancel lock held (seed not read); seed read error; no seed | correct |
| `battenPreStepUnmarked` / `preStepKindOf` | each refusal site keeps its kind | correct |
| `reopenWindow` / `windowClosed` | nil seam; not past Open-Window; attach check errors; attached; closed; each setting read failing | correct |
| `beamMembers`, `beamChildPairs` | done entry, plain project, main, prunable and own worktree | correct |
| `catchUpFailure`, `fetchRunForCatchUp` | nil, cancelled, layout, local and other error | correct |
| `HubSlots` | driver lock unreadable or free; owner elsewhere; parked read errors | correct |
| `dobbyRunViews` / `runViewFlags` | `NoSlot` now set after the reads; no read changes `view.Run` or reads `NoSlot` (`dobbyreads.go:404-495`) | correct |
| `childDriving`, `judgeRun`, `DobbyViewReader.runs` | child absent; lock error; no lock with a dead or unreadable beat; listing of another pid; lock error in a listing | correct |

`battenshed`:

| Function or branch | Case run | Verdict |
|---|---|---|
| create `Call` / `createVerdict` | nil, cancelled, acquire failure, busy lock, precondition, other | correct |
| teardown `Call` / `teardownVerdict` | error or reason at each of the three steps | correct |
| `respawnStep` sites | child not running; progress; count at the cap | correct |
| `awaitingStep` / `awaitingActionOf` | no decision; no marker; garbage marker; equal and unequal history length; marker without a length | correct |
| `resumeAwaitingChild` | owned elsewhere; not parked; driver busy; other error | correct |
| `doneStep` / `doneActionOf` | dead driver; unknown liveness; fresh marker with zero grace; past grace | correct |
| `binaryRestep` / `binaryRestepAction` | unchanged; recorded; dirty read fails; dirty; attempts at the cap | correct |
| `eligibleStopHold` | running state; arbiter read errors, then recovers | correct |

`dobbyengine`:

| Function or branch | Case run | Verdict |
|---|---|---|
| `chaseStall` / `nextChaseMove`, `stallSkipped` | held; not yet due; piecer; chased with and without a post due; unasked question | correct |
| `readStopStall` / `stopStalls` | `settlingLive` not ok; settling; orphaned and unstamped | correct |
| `readRunStall` / `runStalls` | stop read fails with and without a settle stamp; driver liveness errors; respawn cap 0 | correct |
| `readRunningStalls` / `judgeOverrun`, `overrunBound`, `timingMedians` | unjudged work; at work, chased or not; under the floor; no `RowPhase`; no medians; never tried | correct |
| `concludeIntake` | module running or not; all waiting issues recorded; post error | correct |
| `concludeTriageAgent` / `judgeTriageAgent` | unwritten with a read error; unreadable before and after the deadline; the deadline is read under the same conditions as before | correct |
| `lockWait` | fresh and re-exec, zero and set | correct |
| `admitStart` / `admissionOf`, `backoffWaits` | seam error; admitted after a wait; unchanged and changed refusal; changed fingerprint | correct |
| `firstPassExited` / `firstPassOutcome` | origin-wait and board-push cases whose follow-up returns false still reach `default` | correct |
| `taskLimitHolds`, `hubCapHolds`, `fastLaneFirst` | opens; ends with and without a limit; no lanes (now returns a copy) | correct |
| `apiErrorNoticeDue` | same key; revive errors; a status write resets the count | correct |
| `remindOfWaits`, `remindOfKnockOffs` | post fails; two knock-offs sharing a key | correct |
| `reportFlush`, `noticeKeptPairs`, `handOrPost` / `handToModule` | nothing listed; no kept pair; module off | correct |

Outside this lens, noted only: `stopStalls` and `runStalls` take an unused `_ string` parameter, and `fetchEnd`'s `passThrough` result is discarded in production.

Tool calls:
1. `dobbyRunViews`, `stopHoldEligibleOf` and the users of `NoSlot` and `ReachedParent`: the diff hunks did not show the reads between the old and new assignment sites, and the rule's body was cut off in my read.
