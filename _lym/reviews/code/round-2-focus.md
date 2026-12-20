---
round: 2
focus:
  - "internal/runplan/suspect.go (its former tests in internal/websterengine/suspect_test.go are deleted): which kept test holds each rule, including picking the run's start and last head by ancestry rather than batch number, and relative-path resolution under a subdirectory pane cwd? Check whether each test would fail with its rule broken."
  - "internal/websterengine/resetflow_test.go, step 'a merge in progress refuses', and every other real-git test reaching refuseMidMerge (reset, record-batch, recover-batch, the re-check): would any of them fail with the mid-merge guard removed?"
  - "internal/websterengine/audit.go, ClassifyViolation: which real-git test holds the facts the adapter computes (run directories, the innermost or other worktree claiming a write, the linked _lym target, ignored files)?"
  - "internal/websterengine/verifygate.go, newVerifyGate: does a test drive a verify that fails twice through NewVerifyGate and check the not-passed result, the report at VerifyGateReportPath and the fork or cold fixer choice?"
  - "internal/webstercli/verbs_test.go and the deleted internal/websterengine/verifygate_test.go: for each assertion named in the Loosened-Check trailers of commits ba950b705 and af4734de8, does a kept test or core row hold it, and does the trailer give a measured cause for dropping it?"
---
