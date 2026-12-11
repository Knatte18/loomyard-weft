---
round: 2
focus:
  - "internal/battencli/window.go, reopenWindow and windowClosed, called from battenPreRun in internal/battencli/arm.go: on a run resumed at Worktree-Teardown whose task worktree is gone (let through by ownerPreflight in internal/battencli/owner.go), can any setting read or client check make battenPreRun fail instead of letting the teardown finish? The setting closure in internal/battencli/wire.go locates the task worktree and refuses an absent one."
  - "internal/battencli/reopen_window_test.go: does a test drive battenPreRun at Worktree-Teardown with a gone task worktree, with both the client check and the close_window setting read failing, and would it fail if the setting read ran before the client check?"
  - "The description of window closing and reopening in internal/battencli/cli.go (battenVerbTexts.Run.Long), docs/overview.md (the batten section, both the Close-Window paragraph and the paragraph on the Open-Window, Seed-IDE and Open-IDE rows), internal/battenshed/doc.go, and the doc comments on battenPreRun and reopenWindow: do they agree with the code, and do they state what the decision record asks about the missing Close-IDE row and the run place count?"
  - "internal/reedengine/probe.go, the probeCapability warning for a missing optional subcommand: does its message describe the effect for every subcommand in optionalSubcommands, detach-client included?"
---
