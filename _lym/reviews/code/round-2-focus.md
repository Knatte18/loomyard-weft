---
round: 2
focus:
  - "internal/dobbyengine/runstall_test.go newStallHarness and internal/dobbyengine/severe_test.go: do any tests still fill the DeclaredWait, VerifyMarker, TimingMedians or RowPhase seams with hand-written fakes, where production fills them from battencli, reportcli and reportengine, against PATTERN-test-stand-ins?"
  - "internal/battencli/dobbynotice_test.go: are the plan-ahead record, the raddle state, the approval file and the verify marker written by their owning modules' writers, or still as raw bytes by a local helper?"
  - "internal/dobbyengine/runstall.go readRunningStalls and readGateStalls, and runNotice and noticeCondition: after a failed declared-wait, holders, verify-marker, task-worktree, child or agents read, is a recorded stall kept without being chased with an empty detail, and without a second chase once the read works again?"
  - "internal/dobbyengine/runstall.go AwakeSince calls for the gate, verify and row-overrun stalls: does a test fail when sleeps or pauses are dropped from them?"
  - "internal/beamcli/dobbydeps.go timingMedians and the SevereDeps.TimingMedians seam: does a dobby stop reach the whole-archive read and the journalctl spawn through a context?"
---

The focus lists where round 1's gating findings sat, as questions for the round-2 reviewer to settle from the code as it now stands.
