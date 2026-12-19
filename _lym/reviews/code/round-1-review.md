---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/accountstore.go#mergeUsage
    summary: The Scope asks to drop the stored five-hour window when a fresh reading carries none, but mergeUsage drops a lacked window only once its reset is at or before the reading's latest ReadAt, a narrowing no Added after Discussion entry or ruling records.
    fix: Leave the code in place and defer the finding to the run's parent. The parent rules whether dropping a lacked window only after its reset meets the Scope, or whether the Scope's drop on the first reading that lacks the window is required. Until the reset, a lacked window keeps its figure, at most five hours old since readWindow in accountverbs.go refuses a reset further ahead than the window's length, and the pick and the fallback cap still weigh it.
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description says a dropped window on a plan whose next window has not started binds nothing, just as a reset window at 0% would, but forecast.go shows otherwise: the fallback cap now holds an unrated account with no five-hour reading where a reset reading showed room, and a reset window still forecasts its burn against the five-hour target."
    fix: "In _lym/landing/summary.md, under Design decisions, replace the sentence \"It binds nothing in that time, just as a reset window that counts as 0% used would.\" with the behaviour forecast.go has: the five-hour forecast no longer refuses or bounds sessions on that account, and while no rate is measured the fallback cap holds it as for an account with no five-hour reading (fallbackCapHolds returns true for a record without five_hour), where a reset reading left room. State this in the summary's prose without changing code."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:189
    summary: The user reference still says only that a window the account never reported never refuses, while the diff makes a reported window drop from the record and read as absent once a later reading lacks it and its reset has passed; the matching doc.go sentence was rewritten but this one was not.
    fix: "In docs/reference/claude-accounts.md line 189, rewrite the second clause to match doc.go lines 190-193: a window missing from an account's record of other windows never refuses, and a reading that lacks a window drops the stored one once its reset has passed, so an account whose plan drops a window shows it as absent instead of the old figure."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/hookcmd_integration_test.go:194
    summary: The busy-file fix routes one stub through writeExecutable, but the date stub at line 194 and the turnhook and lym stubs newTurnHookFixture writes at lines 265 and 269 are still written with plain os.WriteFile inside parallel subtests and then run, so they keep the same text-file-busy exposure.
    fix: "In internal/shuttleengine/claudeengine/hookcmd_integration_test.go, replace the os.WriteFile calls with mode 0o755 at line 194 (the date stub), line 265 (hookPath) and line 269 (the fixture's lym stub) with writeExecutable(t, path, content), which envfile_integration_test.go declares in the same package claudeengine. Leave lines 625 and 693, which run before t.Parallel."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: Commit 8ac34bc, the writeExecutable ForkLock fix, traces to no point of the Goal, and neither its one-line message nor the change description says why it is in this task.
    fix: "Add a line to _lym/landing/summary.md, under Tests, naming the change: writeExecutable in envfile_integration_test.go now writes under syscall.ForkLock, and TestShellGuardDenies_PythonRowAsksTheHubOnAMatch writes its stub lym through it, so a child forked by a parallel test cannot hold the stub open for writing and fail its start with text file busy. Name the gate failure that forced it if the writer met one; that such a failure was met in this run is unverified, since no record of it was read."
  - id: F6
    severity: NIT
    class: scope
    origin: handler
    location: internal/shuttleengine/claudeengine/accountstore_test.go#TestMergeUsage
    summary: No TestMergeUsage row pins the drop condition's boundary, a stored reset equal to the reading's latest ReadAt, which the comment and the change description say drops the window.
    fix: "Add one row to the merges table in TestMergeUsage, after AStoredWindowTheReadingLacksIsDroppedOnceItsResetPassed: stored five_hour window(10, 150) and seven_day window(20, 900), read seven_day {UsedPercentage: 30, ResetsAt: 900, ReadAt: 150}, want the seven_day reading alone. That the row fails once the comparison in mergeUsage becomes >= is unverified until it is run against that change."
---

### [MEDIUM] The drop waits for the lacked window's reset, which the Scope does not ask for

**Location:** `internal/shuttleengine/claudeengine/accountstore.go#mergeUsage`

**Issue:** The amended entry's Scope reads "When a fresh usage reading carries no five-hour window, drop the stored one and treat the window as absent".
`mergeUsage` keeps a stored window the reading lacks while `window.ResetsAt > readAt`, and drops it only after that.
This fixes the reported case, whose reset was eight days past, and the summary argues for it under Design decisions.
Still, it is the writer's own narrowing: the record holds no `Added after Discussion` entry and no ruling on it, and the summary does not name it as a parent correction.
While the reset is ahead, a plan that lost the window mid-window keeps its last figure, and the pick and the fallback cap weigh it.
That figure is at most five hours old, since `readWindow` refuses a reset further ahead than the window's length.
The parent rules on whether this holds.

### [MEDIUM] The change description misstates what a dropped window binds

**Location:** `_lym/landing/summary.md`

**Issue:** The summary says that on a plan whose next window has not started, the dropped window binds nothing, "just as a reset window that counts as 0% used would".
In `forecast.go`, `fallbackCapHolds` returns true when the record has no `five_hour` window (`!read`).
So an unrated account whose five-hour window was dropped is held by the fallback cap, where a reset reading returned false and left room.
A reset window also still forecasts `used + (burn+extra)*reach`, and `refusalUntil` and `fitRefusal` judge that forecast against the five-hour target.
A lacking window skips both checks.
The behaviour follows from the Goal's "treat the window as absent, as for A", but the description claims the two states are equivalent, and they are not.

### [LOW] The user reference keeps the old absent-window rule

**Location:** `docs/reference/claude-accounts.md:189`

**Issue:** The line reads "A window whose reading has reset reads fresh, and a window the account never reported never refuses."
The diff rewrote the same sentence in `doc.go` for the new rule, but this one was left as it was.
It now omits that a reported window drops out once a later reading lacks it and its reset has passed.

### [LOW] Sibling stub writers keep the busy-file exposure

**Location:** `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:194`

**Issue:** The `date` stub at line 194 is written inside the parallel subtest `failing_date_still_appends_the_payload_with_no_time`.
`newTurnHookFixture` writes its `turnhook` and `lym` stubs at lines 265 and 269, and parallel subtests call it.
All three use plain `os.WriteFile` and are then run, so a fork by another parallel test can hold them open, which is the cause the second commit names.
The fix reaches only the python-row stub.

### [LOW] The ForkLock commit is not accounted for in the task

**Location:** `_lym/landing/summary.md`

**Issue:** Commit 8ac34bc's message is the single line "fix: write the python hook test's stub lym without a concurrent fork holding it open".
No Goal point asks for it, and the change description never mentions it.
The change is test-only and sound: it follows the `syscall.ForkLock` precedent in `internal/testkit/lymbin/lymbin.go`.
Its presence in this task is still unexplained.

### [NIT] The drop boundary has no row

**Location:** `internal/shuttleengine/claudeengine/accountstore_test.go#TestMergeUsage`

**Issue:** The new drop row uses a stored reset of 100 against a ReadAt of 150, and the keep row a reset of 100 against a ReadAt of 50.
No row has the reset equal to the ReadAt, so the strict `>` in `mergeUsage` that the comment and the summary describe as "at or before" is not pinned.

## Rejected

- The "absent, the account's plan has no such window" text in `accountadmit.go#windowFactText` reads falsely for a window dropped because its next window has not started (lens:code-correctness): the Goal asks that the window read as absent, as for A, and quotes A's text as the display wanted. Rewording the reason lies outside the Goal, and F1's ruling covers the not-yet-started case.
- The narrowed drop condition as a LOW design defect (lens:code-correctness): this is the same defect as F1, kept there as a decision for the parent.
- The duplicate sibling-stub finding from lens:code-affected-set: merged into F4.
- Merge danger: the `two-way` door and the `claudeengine` blast radius hold. The usage record's shape is unchanged, a dropped window is a cache entry the next reading restores, and older binaries read a missing window as lacking, the same way this change does.
