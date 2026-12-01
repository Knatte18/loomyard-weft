---
round: 1
focus:
  - "internal/fabricengine/export_test.go, pushRecorderFor and swapPushRecorder: can a registered root leave a push unrecorded or record it with another test's recorder?
    Check nested or shared roots (`filepath.Dir(warpPath)` against the fixture layout), the map's random iteration order, and the symlink-resolved spelling of a path."
  - "internal/fabricengine/export_test.go, the `init` that replaces `spawnDetachedPushFn` for the whole test binary:
    does any test left serial, or any test outside the commit family, still swap that seam or depend on the old whole-process recorder, and does a push no recorder covers now spawn a real process where it was recorded before?"
  - "commit_integration_test.go and commit_partial_integration_test.go: every test newly marked parallel shares no process-wide state (working directory, environment, replayers, package-level hooks) with its siblings.
    Check the `t.Parallel()` calls added to parents and their subtests, and the recorder `Err` field being set after registration."
  - "anchorchange_integration_test.go, `anchorMoverTemplate`: is the copied pair identical to what `hubforge.AddPair` made per row, and do the rows that still call `AddPair` for `stayer` or reanchor the prime behave as before?
    Check that the rows sharing one hub (the refusal rows) keep their intent."
  - "Tests still check what they say: no assertion, tolerance or limit was widened or removed in an existing test, and the removed `// Serial:` comments were the only rationale dropped."
  - "Scope against the answer key: the goal asks to split `TestAnchorChange` into parallel rows and cut git spawns in the serial tests.
    Does the diff do that and nothing the entry does not license?
    The commit messages carry no before and after timing, so check any claim of speedup against the figures the messages hold."
---

The decision record holds only the board entry under `## Goal`; its other sections are empty, so the entry is the measuring stick.
