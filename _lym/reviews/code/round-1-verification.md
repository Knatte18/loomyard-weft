---
round: 1
entries:
  - key: import-step-test-fakes-worktree-build
    status: closed
    finding: F1
    reason: "ad9bba802: step_integration_test.go builds in a CopyHub prime worktree and Step.Build is a counting wrapper over gatecli.BuildWorktree, nil on the no-build row, with the put-back note asserting gate.build exited 1"
  - key: build-key-name-declared-twice
    status: closed
    finding: F2
    reason: "669dd928a: gateslot.BuildKey is exported and used in keynames.go and config.go, and gatecli/keynames.go aliases it as buildKey = gateslot.BuildKey"
  - key: dotnet-program-name-declared-twice
    status: closed
    finding: F3
    reason: "0f08e3db3: sourceformat.DotnetProgram is the only declaration, and unusedimports/remover.go drops its local constant and imports sourceformat"
---
