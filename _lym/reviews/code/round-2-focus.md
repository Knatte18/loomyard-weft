---
round: 2
focus:
  - "internal/beamcli/dobbyintake_integration_test.go, TestHubIntakeDeps_ReadsTheBoard: where do the hubissues.IssueRead values and their trust verdicts fed to the unrecorded-issue filter come from, does that satisfy PATTERN-test-stand-ins, and do the test and the beamcli table in docs/research/no-fake-other-modules/loom-landing.md match what the decision record, its Added after Discussion entries included, asks for?"
  - "internal/dobbyengine/intake_test.go, the intakeHarness closures (Level, Notes, EntriesCreated, List, Post): which seams does the decision record ask to move onto the real beamcli wiring, what does the diff move, and do the reasons given in _lym/landing/summary.md and docs/research/no-fake-other-modules/mail-board.md hold against the exported dobbyengine.Run in internal/dobbyengine/loop.go, which runs the intake step through Deps.Intake?"
  - "docs/research/no-fake-other-modules/mail-board.md, the rows for the intakeHarness closures: do each row's verdict and replacement text name everything the closure stands in for, both beamcli's board filter over boardengine and GitHub through hubissues for List?"
  - "internal/beamcli/dobbyintake_integration_test.go, the comments around the cmpopts.IgnoreFields comparison that drops Handle and Created: does each claim match what the assertions below it check?"
  - "_lym/landing/summary.md, the dobbyintake.go bullet: do its claims about unrecordedOpenIssues hold now that the board is loaded after the GitHub read, including for an issue the board records while that read runs?"
---
