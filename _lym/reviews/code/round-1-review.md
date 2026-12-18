---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/battencli/wire_seams_test.go:229
    summary: the new seam RaddleFile.Parked is missing from battencli's intentionallyNil map, which lists every other RaddleFile seam batten leaves nil, so TestWire_EverySeamFilled reports it as an unfilled seam
    fix: "In internal/battencli/wire_seams_test.go, add the entry \"RaddleFile.Parked\": \"raddle-only seam, batten runs no raddle row\", to the intentionallyNil map, between the RaddleFile.ReleaseParts and RaddleFile.Notify entries."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/raddlewiring.go:271
    summary: the live Parked seam uses the park test alone, so the notice names a filed task as held back even when it was released before a park was set on it or its project, or is done
    fix: "In the Parked closure in internal/loomcli/raddlewiring.go, append a slug only when parks.Of reports a park and the task still stands unreleased: look the task up in the ListTasksFull result and require that its status is draft and its Released stamp is zero, the condition releaseUnparkedRaddleParts tests at internal/boardengine/raddlefile.go:261. Use the draft-status check that boardengine exports to loomcli. It is unverified whether isDraft is exported; if it is not, test the status the way loomcli's other board readers do. It is also unverified that every release path stamps Released: stampReleases is defined in internal/boardengine/queue.go:81, but its callers were not read."
---

### [MEDIUM] battencli's seam table misses RaddleFile.Parked

**Location:** `internal/battencli/wire_seams_test.go:229`

**Issue:** `TestWire_EverySeamFilled` (tier 0, `wire_seams_test.go:317`) fails for every seam of `c.env` that is nil after batten's `wire` and has no `intentionallyNil` entry.
Batten runs no raddle row, so it leaves all `RaddleFile.*` seams nil, and the map lists each of them (`wire_seams_test.go:219-231`) except the new `RaddleFile.Parked`.
The diff added `Parked` to `RaddleFileDeps`, and to the seam list in `internal/shedrecipe/entries_raddle.go:126`, but missed this table.
This is the wiring-completeness gap the focus directive asked about.

### [LOW] The notice can name a released or done task as held under a park

**Location:** `internal/loomcli/raddlewiring.go:271`

**Issue:** `Parks.Of` (`internal/boardengine/park.go:29-50`) judges only the park and never the task's status.
The operator or an orch may park any entry at any time (`park.go:56-81`).
If a filed task, or its project, is parked after the filing released the task but before the notice, `Parked` still names it.
The notice then says the task is released "once its park lifts", though it already is.
In the tasks shape the window is short.
In the beam shape a child `lym` run sits in it, and a halt followed by `lym loom resume` widens it to however long the resume waits.
At release time the test is the same as the one `ReleaseRaddleParts` uses (`internal/boardengine/raddlefile.go:331-349`): a draft under a park is left draft, so the tasks the filing itself left unreleased are named correctly.

## Rejected

- The failed park read in `finish` halting the row before the notice: on resume, the filing is skipped through `AlreadyFiled`, the beam release is skipped because `PartsReleasedHash` matches, and the notice is sent once. Nothing is refiled or re-released, so halting is consistent with the other steps 4 to 6.
- No test for the `Parked` error halt: under the test-economy rule a single branch gets a test only if it broke before or guards something critical, and this halt does neither. The resume path it shares is already covered by `AFailureAfterTheFilingHaltsAndTheRetryFinishesWithoutTheChecks`.
- The unchanged "bar one under a park" sentences in `internal/loomshed/doc.go:194` and `internal/loomshed/raddlefile.go:133`: they describe release behaviour, not the notice, and are still accurate.
- Scope: every hunk traces to the Goal's two points or is an edit one of them forces. No other notice carries the fixed park claim.
- Merge danger `two-way` with blast radius `loomshed`: the diff changes the text of a notice the orch reads, but no record or board format, no config meaning and no data. The new board read is a read only.
