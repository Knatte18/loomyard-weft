---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D9 keeps the three rules as loop-flow steps as proposed, but under a hold of about 100 ms and a ReexecLockWait of 400 ms rather than tens of milliseconds and a few hundred. Self-check showed a tens-of-ms rewrite can land before Run reads the record (loop.go:364), making the rewrite step pass with no suppress branch reached. Each step also sets the fresh-start wait below its hold, and the rewrite step asserts the rewrite landed before Run returned. That way a start misread as fresh fails every step. The unverified hook was checked: none exists (lock.go:41-45 calls the OS wait directly), and D9 says so."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "D1's battencli bullet takes the six named rules as candidates as proposed. Taken alone, that option would delete the wired tier0 tests and leave no test of battenCLI calling each function: no tier1 flow reaches preDriveCheck (arm.go:860) or reopenWindow (window.go:66). So D3's battencli bullet adds one tier0 wiring test over the tier0 rig, one case per moved rule, and D2's tier0 rig holds what that test needs. The rules are not moved into tier1 flows, which would raise the git calls D5 cuts."
  - id: F5
    disposition: fixed-differently
    reason: "The sleep-seconds comparison is replaced by a tree check, and the sleep figure is kept only as a sampled figure in the change description, as proposed. The proposed bound on holding a lock and the ban on sleeping for a lock would fail the tree D9 describes. A refusal step holds the lock through holdLoopLock until its step ends (loop_test.go:708-717), and the rewrite step sleeps before UpdateState (loop_test.go:447). So the criterion bounds set lock waits and timed sleeps before a release or rewrite at 500 ms, bans other lock-test sleeps, and ends a refusal step's hold with its step."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The unverified fact is false. A calls entry holds call_id, gate_key, counts, slug and start, with no filter and no command (lym gate report output), and a package_costs row holds host and measured with no call_id. So D10 names as evidence the whole-package tier1 command this change's own session ran, plus the calls entry of this slug whose start is the latest before the row's measured time, with its call_id and test counts."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report — discussion

## Changes

Before any change, each finding's premise was checked against `internal/dobbyengine/loop.go:390-411`, `loop_test.go:418-547` and `:708-745`, `internal/lock/lock.go`, `internal/beamcli/dobbydeps.go:445`, `internal/battencli/flowrig_integration_test.go`, `catchupflow_integration_test.go`, `testmain_integration_test.go`, the battencli test files F4 names, the `test-growth-guard` board entry and `lym gate report`.
Every premise held.

- F1 (fixed differently): D9 is now titled "Lock tests wait only short, test-chosen waits".
  It keeps the three rules as loop-flow steps, with today's test locations.
  Each step holds the lock for its own run only.
  A release or rewrite comes after a hold of about 100 ms under a `ReexecLockWait` of 400 ms.
  A fresh-start wait below the hold makes a start misread as fresh fail the step, and the rewrite step asserts the rewrite landed before `Run` returned.
  D9 also says that no hook marks the start of the wait, and what risk remains on a stalled machine.
  The D9 criterion names the three steps.
- F2: D9 now says the field's zero value waits `lock.ProbeGrace`, so the production builder in `internal/beamcli/dobbydeps.go` leaves it unset; only tests set it.
  The D9 criterion names the zero rule.
- F3: D10's third bullet defines the per-row count of copies over `copyHub`, `copyRegistered` and `beamHub`.
  The `copyRegistered` call inside `beamHub` is not counted again.
  The count is read at the merge base through `git show` and at the tip.
  The empty-object table is named as the evidence.
  The D5 criterion names the per-row count.
- F4 (fixed differently): D1's battencli bullet adds the six named rules.
  D3's battencli bullet adds one `tier0` wiring test, with one case per moved rule.
  D2's `tier0` rig holds what that test and the D7 guards need.
- F5 (fixed differently): the D9 criterion now bounds set lock waits and timed sleeps before a release or rewrite at 500 ms.
  It bans any other lock-test sleep and ends a refusal step's hold with its step.
  The sleep figure stays only as a sampled figure in the change description.
- F6: the Auto-mode assumption grounds the no-cap pick in `test-growth-guard`, and Open risks' second question names it.
  In `support-log.md`, the Rejected alternatives cap bullet and Q5 now give that reason too.
  The self-check found one more twin: Turn 1 now says the entry was read in review round 1.
- F7: D9 drops the injected clock and says the waits are real and short.
  Its Rationale says the re-exec subtests wait test-chosen `ReexecLockWait` values and fixed holds, and that only the fresh-start subtest waits `lock.ProbeGrace`.
  The twin in `support-log.md`, the Rejected alternatives bullet on keeping the real-lock subtests, now gives the same reason and points at D9.
- F8 (fixed differently): D10 names the evidence for a whole-package run as described in the frontmatter.
- F9: the D2 criterion allows `internal/battencli/testmain_integration_test.go` and its TestMain seam types, such as `pairPushCounter`.
- F10: D1 states the ground for its table tests: the board entry's method, with tables holding one rule's cases and flows asserting only wiring (D3).

No test was added or changed, so nothing needed a red check, and this artifact round runs no gate.

## Self-check

- fix-consistency, MEDIUM: the fresh-start guard sentence does not hold for the rewrite step. Fixed: the rewrite step asserts the rewrite landed before `Run` returned (merged with the claims, way-forward and proposal findings on the same sentence).
- fix-consistency, LOW: Turn 1's read list does not name `test-growth-guard`. Fixed: Turn 1 notes that the entry was read in review round 1.
- fix-claims, MEDIUM: the guard sentence is false for the rewrite step. Duplicate of the item above, fixed.
- fix-claims, MEDIUM: the 500 ms hold bound cannot hold for refusal steps under `holdLoopLock`. Fixed: the criterion bounds set waits and timed sleeps only, and a refusal step's hold ends with its step.
- fix-proposal, MEDIUM: a tens-of-ms rewrite can land before `Run` reads the record, and a release can land before the wait. Fixed: the hold is about 100 ms under a 400 ms wait, and D9 states the risk that remains.
- fix-proposal, MEDIUM: F4's first option alone leaves the moved battencli rules' wiring untested. Fixed: D3 adds one `tier0` wiring test, and D2's rig holds what it needs.
- fix-proposal, MEDIUM: "sleeps only for such a hold" rules out the rewrite step's sleep. Fixed: the criterion names a timed sleep before a release or a rewrite.
- fix-way-forward, MEDIUM: the guard sentence is wrong for the rewrite step. Duplicate, fixed.
- fix-way-forward, MEDIUM: a refusal hold spans the whole flow. Duplicate of the hold-bound item, fixed: D9 says each step releases the lock when it ends.
- fix-way-forward, MEDIUM: the rewrite step's sleep is not a hold. Duplicate of the proposal item, fixed.
- fix-way-forward, MEDIUM: nothing links the `package_costs` row to a `calls` entry, and no entry records the command. Fixed: D10 links them by slug and by the latest `start` before `measured`, and names the command from this change's own session.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
