---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer report

## Changes

- **F1** (commit `453e93a27`): `boundAPIErrorStall` in `internal/shuttleengine/apierrorretry.go` now holds a re-sent turn's new API error for `apiErrorRetryBackoff` of awake time before it reads the usage limit or ends the run. The comments on the constant, the function and the usage-limit read say so.
  - **Test:** `TestWait_APIErrorRetry` has a new row, "a re-sent turn that hits the usage limit stands, though the limit is readable only after its turn end". It differs from the row the `fix` key proposed, which answered the limit at once and would have passed without the change. The fake engine now takes `usageLimitLanded`, so the limit reads true only 10 s after the re-send, and the row's `usageLimited` flag became `usageLimitLine`.
  - **Red-checked:** with the new switch case removed, the row failed: outcome `api-error` with `usage_limit` and death cause `api-error`, where it wants `timeout`. The case was then restored and `git diff` was empty.
  - **Unverified:** that 30 s always covers the transcript write. The code says only that a marker can land after the tick that folded its signal (`internal/shuttleengine/waitshadow.go`), and the late write was not reproduced.

## Self-check

All lenses returned a report.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings. It noted, outside this change set, that the `refusedResume` check in `retryAPIError` reads the usage limit on the same tick as its turn-end line.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
