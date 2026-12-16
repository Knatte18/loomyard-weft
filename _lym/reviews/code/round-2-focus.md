---
round: 2
focus:
  - "internal/unusedimports/step_integration_test.go#TestStepRun: what fills Step.Build? In production it is a closure in loomcli's formatStepOf over gatecli.BuildWorktree. Settle it against PATTERN-test-stand-ins, and whether the kept, put-back and no-build rows still check what they say."
  - "The gate build key name (internal/gateslot/keynames.go, internal/gatecli/keynames.go) and the .NET program name (internal/unusedimports/remover.go, internal/sourceformat/format.go): is each declared once and referenced everywhere, as PATTERN-code-conventions asks?"
  - "internal/unusedimports/step.go#Step.Run and putBack: what state does the worktree hold on each failure path, including a put-back that fails after a passing build? Does the package doc in internal/unusedimports/doc.go claim no more than that, given an untracked, non-ignored output of the remover or the build?"
  - "_lym/landing/summary.md, Merge danger: does the stated blast radius cover the gateslot.Config decoding and ConfigSpec category changes that every gate call loads, and the build path of lym gate red-first?"
---
