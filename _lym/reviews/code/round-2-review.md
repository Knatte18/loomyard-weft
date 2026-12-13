---
verdict: APPROVED
findings:
  - id: F3
    carries: F3
    severity: MEDIUM
    class: consistency
    location: docs/overview.md:517
    summary: "The report documents still promise reads of removed raddle stores from the board's history without the limit a squash puts on them; ruling arbiter-r1-fedcc1 accepts the loss and asks the fixer to state it"
    fix: "State the limit at each place that promises the read. In docs/overview.md, after the sentence ending `lym report raddle` still reads it from the board branch's history (line 517), and at the raddle report sentence in the report module's bullet (line 1067, `for a store a prune removed, from the branch's history`), and in the # Raddle section of internal/reportengine/doc.go, add: once fabric.bolt_squash has folded the days, a store added and removed within one folded group, or removed before the baseline, is no longer read, and surviving commit times move to the folded group's commit. The doc comment of ComputeRaddle in internal/reportengine/raddle.go makes the same promise (`or held before a prune removed it`), so qualify it the same way. The record accepts the loss itself, so change no code."
  - id: F8
    carries: F8
    severity: LOW
    class: consistency
    location: internal/fabricengine/boltsquash.go#Bolt.Squash
    summary: "The Squash doc comment does not record the folded-read-tip case that ruling arbiter-r1-88ef06 asks the fixer to record there"
    fix: "Add to the doc comment of Bolt.Squash, after the sentence on the closing pull: When the tip the squash read is itself folded, a board commit made before the closing pull has no twin to replay from, so the board keeps the ordinary handling of a diverged board, which drops no commit; that needs a board with no commit for over seven days and a board write during the attempt. Change no code."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

The fixes for the other prior findings hold.
The two open findings are documentation that the arbiter's rulings ask the fixer to write, and the branch holds neither.

The focus entries were settled as follows.

- The switch check sits inside the one flow test.
  It asserts off before anything else and on after the last step, so no pull follows the config write.
  The fixer report records the red runs for a wrong yaml tag and a template default of true on both layouts; I did not rerun them.
- The expiry assertion excuses only what the weft branch reaches, so a stray ref or reflog holding another replaced commit fails it.
- The report documents do not state the limit (F3); the loss itself is accepted on record.
- A failed or skipped closing pull reaches the returned error, the event and the log line with the statement that the squash is pushed.
  A failed state write still records the event and the log line.
- A folded read tip keeps the ordinary replay, as ruled; the doc comment does not say so yet (F8).
- The range's `Loosened-Check` trailers name the raised builder cap and the destructive-guard row.
- The comments and pattern sentences named in the last focus entry match the code.

### [MEDIUM] The report documents omit the accepted limit

**Location:** `docs/overview.md:517`, `docs/overview.md:1067`, `internal/reportengine/doc.go` (`# Raddle`), `internal/reportengine/raddle.go` (`ComputeRaddle`)

**Issue:** `listStoredSketches` finds a removed store only through a first-parent commit that deleted its `store.json`.
A fold leaves no such commit for a store added and removed within one group, or removed before the baseline.
The documents still say the report reads removed stores from the history.

### [LOW] The Squash doc comment omits the folded-read-tip case

**Location:** `internal/fabricengine/boltsquash.go`, `Bolt.Squash`

**Issue:** The comment says the board checkout realigns through the closing pull and says nothing of the case where the verdict keeps the ordinary replay.

## Rejected

- The two names added to `gitrepoPinnedRunBoundMethods` carry no `Loosened-Check` trailer: the test holds that list equal to the methods that run git, so the rows mirror the two new methods and widen no tolerance.
