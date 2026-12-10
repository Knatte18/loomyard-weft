---
round: 3
focus:
  - "internal/landingshed/finalize_queue_test.go: settle whether the tier0 test that pins the Backstop-then-Prune order of the queue upkeep tests the pure function queueUpkeepOrder (in internal/landingshed/finalize_queue.go) directly, and whether any tier0 test in the file still hand-writes a landingqueue.BackstopSeams function (ParentHolds, UpstreamLacks, WriteLanding) that internal/loomcli/landingdeps.go fills in production, which D3 and PATTERN-test-stand-ins forbid."
  - "cmd/lym/filelength_test.go: settle whether the fileLengthRatchet entry for internal/landingshed/finalize.go equals that file's current line count, as PATTERN-file-length asks of a change that shrinks a listed file."
  - "_lym/landing/summary.md: settle whether its Design decisions line names the test that pins queueUpkeepOrder's order by its current name and describes what that test asserts."
---

These entries cover where the queue-upkeep order test and the file-length ratchet were changed most recently.
