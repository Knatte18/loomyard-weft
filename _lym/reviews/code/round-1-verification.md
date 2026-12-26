---
round: 1
entries:
  - key: handpush-no-dry-run-negates-check
    status: closed
    finding: F1
    reason: "7597fe390: refuseUncheckablePushFlags in internal/gitrepo/handpush.go refuses any --no-d* but --no-delete before the first dry run; handPush test covers --no-dry-run with no admit call and no ref on origin"
  - key: handpush-resolves-refs-again-after-check
    status: closed
    finding: F2
    reason: "7597fe390 and 632a7c2aa: planPush passes object names to admit, PushArgs repeats the dry run under the remote-refs lock and refuses changed refspecs or sources; the doc comment and PATTERN-fabric-boundary name the remaining window"
  - key: private-key-body-under-unchanged-header
    status: closed
    finding: F3
    reason: "7597fe390 and 632a7c2aa: secretsOfRun and keysAround in internal/fabricengine/secretfiles.go read the file for a run that holds key lines and report the overlapping key once; broadsync_test.go adds the replaced-body case"
---
