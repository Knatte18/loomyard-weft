---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/machineusage.go: does the first-read take of the newest per-hub reading happen once, by read time, across every hub the machine's hub record names, and are later reads left off the per-hub window readings?"
  - "machineusage.go and accountswitch.go: does a block read as the latest of the machine store's and every hub's per-hub block until it passes, and do the status line and the usage-limit switch both write the machine store under today's merge rule and an internal/lock lock?"
  - "internal/shuttleengine/claudeengine/statusline.go and sessionledger.go: check the call paths against D7 — no --launch merges and appends no sample, a default account records nothing and prints the line without error, a call outside any hub stamps the launch with no hub."
  - "sessionledger.go: check the sample rule (appended on a window change or after a minute), the 10-minute active span, last activity from the stamp or else the newest transcript and subagent transcript write time, 24-hour pruning on write, and that the ledger and sample log are updated under one lock without losing concurrent writers."
  - "internal/claudecli/cli.go, settings.go, command.go: does every launch lym builds, the operator launch included, set the status line to the D7 command with kind, model, launch and refreshInterval at the sample spacing, and --activity only where hooks touch a stamp? Check the kind mapping (producer, perch or fixer row names; orch; operator; else role)."
  - "internal/lymdirs/dirs.go and PATTERN-lym-files: are the registry, usage store, session ledger and sample log named only by lymdirs, with state read through internal/state and tolerant of unknown keys? Is the PATTERN.md and pattern/PATTERN-lym-files.md text the declared change?"
  - "Test economy in machineusage_test.go, sessionledger_test.go and the edited account tests: look for duplicated coverage, tautological expected values, and any assertion or limit loosened in a test that exists at the review base."
  - "Change description and docs/reference/claude-accounts.md: do the claims match the diff, and does the Merge danger section's door and blast radius cover the on-disk record move and the new status line command that older builds read?"
---

Round 1 seed. The range is the account-usage-ledger commits over `31f5bee88`, which implement D6 and D7 of the decision record.
