---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed condition `cut+next+1 < len(log)` still empties the tail when blank lines follow the long line, so the cut moves only when non-whitespace follows the found line break."
  - id: F4
    disposition: fixed
---

## Changes

- F1, `internal/shedengine`: a reroute-cap halt whose producer gave a reason now sets `HaltReport`, and `Reason` stays one line.
  The `HaltReport` docs in `run.go`, `shed.go` and `doc.go` name the case.
  `shed.go`'s sentence is worded as full sentences, because the comment lint refused the listed form.
  Red check: `TestRun_RerouteCapHaltsOnFourthRerouteAndResumeGrantsThreeMore` failed with `HaltReport = ""` in both subtests when the field was emptied.
- F1, `_lym/landing/summary.md`: added a "Reroute cap halt" bullet under "What changes".
- F2, `_lym/landing/summary.md`: `**Door:**` is `one-way`.
- F3, `internal/loomshed/verifygate.go`: the tail keeps a byte cut when only blank space follows the line the cut lands in.
  The summary's "Verify findings" bullet states the exception.
  Red check: the row "a last line longer than the tail window is still quoted" in `TestVerifyFailureFindings` failed, quoting no `Log tail:`,
  against the original condition and again against the review's proposed condition.
- F4, `_lym/landing/summary.md`: the `...` bullet names `capLine` and its 300-byte cap, which stays.
- `lym loom validate-description` passed after the last edit of the summary.

## Self-check

- fix-code-correctness, LOW, a blank line after the long last line still empties the tail: fixed differently from F3's proposal (merged with fix-proposal).
- fix-code-correctness, LOW, the older own-row `HaltReport` sentence contradicts the reroute-cap one: fixed (merged with the two others).
- fix-code-consistency, LOW, the same `HaltReport` sentence: fixed.
- fix-code-consistency, LOW, the summary's "Verify findings" bullet lacks the exception: fixed.
- fix-proposal, LOW, the blank-line case: fixed.
- fix-proposal, LOW, the same `HaltReport` sentence: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
