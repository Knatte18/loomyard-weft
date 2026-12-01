---
round: 4
focus:
  - "Transcript search after the retired accounts list is unset: in internal/shuttleengine/claudeengine/transcriptread.go, `knownConfigDirs` and `addAccountConfigDirs` feed `CarryTranscript`, `CheckResume` (through `registryDirs`) and `LocateSessions`. Take a session launched before this change on a named account's directory such as ~/.claude-work, whose worktree entry holds an old name that `parseAccountNumber` rejects, on a machine whose file no longer holds the retired `accounts` list because the operator ran the load warning's `lym config claude --layer machine --unset accounts`. Does the search still find that session's transcript through a source that does not depend on the retired keys, such as the `config_dir` an `account.json` in a kept run directory records, and does a test pin that case?"
  - "Doc comments and the change description: do the doc comments on `knownConfigDirs` and `addAccountConfigDirs`, `docs/reference/claude-accounts.md` and the design bullets of `_lym/landing/summary.md` state the sources the transcript search actually reads after the diff, including any limit on which pre-change sessions are found?"
---
The focus targets the one gating finding still open after round 3.
