---
round: 2
focus:
  - "internal/boardengine/boltreplay_integration_test.go: does any test that calls t.Parallel also redirect the process-wide logger through logcapture.Capture, and is any comment about who reads the logger's output true given spawn_linux_test.go?"
  - "internal/boardengine/originreconcile_integration_test.go requireEnded and its rows: does each row still assert the entry state and outcome.Removed that the base tests asserted, or does a loosened check lack a Loosened-Check trailer in the review range?"
  - "internal/boardengine/holdwrite_integration_test.go TestHoldWrites: after a refused adopt, fix or clear, does a test show origin's head is unchanged?"
  - "internal/boardengine/ownerset_integration_test.go and pushOwnerCommit: is the startPusher branch (a deferred claim kept committed locally) and the refusal returned after a retry driven by a test?"
  - "docs/research/README.md and docs/research/speed/test-time-remeasure-2026-12-06/report.md: does the outcome text name only this package's change and no other task?"
  - "internal/boardengine/holdwrite.go FixHold and ClearHold: is the stored test hook taken only once the push is reached?"
---

Entries restate the sites of the open findings so the next review checks each against the code as the fixes leave it.
