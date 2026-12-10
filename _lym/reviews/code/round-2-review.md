---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md#Measurements
    summary: "The aim, gatecli's task-gate tier1 under its 20 s target, is still not shown met (after calls 23.8 s alone and 26.6 s beside a tier2 run at loads of 28 to 31). Ruling arbiter-r1-10b2e5 in the record's Rulings accepts this gap, but it is no listed added entry, so the format's rule for held findings keeps it open."
    fix: "No change to the target. The run's parent chooses one. Accept: ruling arbiter-r1-10b2e5 already accepts the gap, with the re-measure filed as board note ts-gatecli-task-followup-10b2e5, and the after figures stand as the change description reports them. Or build what is missing: two more after calls on this branch's tree at a lower load, using the same `lym gate test --gate darn-write --host local ./internal/gatecli` command with the gate status read first, or a further cut such as the study's rank 6 as a new task."
prior:
  - id: F1
    status: resolved
    answer: "The preamble outcome in report.md (lines 9-11) and the README Outcome line (line 473) both name `ts-gatecli-task-gate`. The two texts match apart from folding and indentation. Both say rank 4 is built only in part, and no other line in either text says otherwise."
  - id: F2
    status: resolved
    answer: "test_integration_test.go:1094-1095 keeps the base `helperUnitEnv + \"=3s\"` and its comment, so the net diff leaves that file untouched. The summary's Design decisions bullet and its Measurements note both say 3 s."
  - id: F3
    status: open
    answer: "Held by the parent. Ruling arbiter-r1-10b2e5 accepts the gap, but no listed added entry settles it, so the finding is carried as F1."
  - id: F4
    status: resolved
    answer: "The comment above `const joinMargin` now says a runner the join did not renew would have ended by the time the call ends. That holds: the lease Deadline already includes the grace (detachfront.go:640 and 865 write f.deadline.Add(grace)), and the runner reads the lease every 50 ms, so the requireLive check after the join tells the two cases apart."
  - id: F5
    status: resolved
    answer: "The heading now reads `## Slow checks carry //lym:only` and covers the gatecli farm-rig bullet. A grep of the repository's .md and .go files finds no link to the old anchor."
---

### [MEDIUM] Task-gate tier1 target not shown met (carries F3)

**Location:** `_lym/landing/summary.md#Measurements`

**Issue:** The after figures, 23.8 s alone and 26.6 s beside a tier2 run at loads near 30, sit above the 20 s target that the board entry's aim names.
Ruling `arbiter-r1-10b2e5` in the decision record's `## Rulings` accepts this gap and says later rounds do not raise it again.
The rubric would treat the finding as settled.
The prior-findings rules, though, let a held `decision` finding be resolved only by quoting a listed added entry, and none is listed.
So the finding stays open as a no-code-change `decision` for the parent.
Ruling `arbiter-r1-10b2e5` already makes that call.

## Rejected

- Join cap from a lease already past: if `first.Deadline` had already lapsed before the join, `joinCap` could come out small or negative.
  The run would have been abandoned by then anyway, and `joinGrace` (3 s) guards exactly that.
  This is no new defect.
- `TestRunBuild`'s one-minute unit makes no row wait: the crash rerun announces `0s`, and only the timeout row, at 200 ms, waits on its unit.
- The new PATTERN-test-speed bullet does not clash with "a guard of any package but `cmd/lym` stays at the task gates", since the farm-rig tests are not guards.
- Commit `d0078f42f`'s message still describes the 1 s timeout row that `5869f4707` reverted.
  The net diff and the change description both agree on 3 s, so the stale message is history, not a claim the diff makes.
