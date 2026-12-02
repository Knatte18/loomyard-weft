---
round: 2
focus:
  - "Check where the status line's `--kind` value is derived: `Prepare` in internal/shuttleengine/claudeengine/claudeengine.go passes `sessionKind(spec.Role, spec.ConfigRole)`, and D7 asks for the run's row name. Settle whether the value that reaches the ledger is the recipe row name for a producer, perch or fixer, and whether every doc naming it (`--kind` help in internal/claudecli/cli.go, claudeengine/doc.go, docs/reference/claude-accounts.md, _lym/landing/summary.md) matches the code."
  - "Check that `readUsage` in internal/shuttleengine/claudeengine/accountstore.go, and any other function only tests call, is not left in a production file."
  - "Check how machineusage_test.go in internal/shuttleengine/claudeengine builds the hub list the engine reads: settle whether it comes from the real `hubregistry` records or from a literal list handed to a seam field on `Claude`, and whether `recordedHubAccountDirs` is exercised."
  - "Check any assertion the diff loosens in tests that exist at the review base, such as `checkOpenCreelFiles` in command_test.go and the migration check in accountmigrate_test.go, against the `Loosened-Check:` trailers on the range's commits."
---
