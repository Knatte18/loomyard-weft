---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountmigrate.go: does the migration run only when the retired keys are present and registered_accounts is empty, keep each account's windows, register ~/.claude-account<n>, and seed usage so the first pick is not blind? Check failure paths and idempotence on a second run."
  - "internal/shuttleengine/claudeengine/accountpick.go: does the pick weigh headroom against time to reset for both the five-hour and seven-day windows, prefer the account whose headroom expires soonest while under its thresholds, and count a missing window as unlimited? Check zero, past or unknown reset times, ties, and accounts over a threshold."
  - "internal/shuttleengine/claudeengine/accountverbs.go: does `lym claude account show` print the pick's reason, and does the output stay correct when no account is registered or usage is unread?"
  - "internal/boardengine/beammodes.go and internal/hubgeom/beammodes.go: do the README Settings rows cover gate slots, farm on/off with host, each registered account (number, five-hour and seven-day use with reset times, reading age, the account a new worktree gets now), and a warning row for no registered account or a retired key still set? Check the empty and failed-read paths, and that the loose line is replaced by table rows."
  - "Scope: does the diff add a per-entry account column, which the Goal rules out, or touch unrelated settings, or leave any Goal item unlanded?"
  - "Docs and comments: does docs/reference/claude-accounts.md and the package docs (doc.go files) match the new pick rule, migration and rows as the diff leaves them? Do repository documents name the tooling that wrote the change?"
  - "Tests: do accountmigrate_test.go, accountpick_test.go and accountverbs_test.go assert independent literal values, and is any assertion loosened in the changed hubgeom/accountkeeper tests that exist at the base?"
---

Seed focus from the decision record's Goal (three items) mapped to the 26 changed files.
