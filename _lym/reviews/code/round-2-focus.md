---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/transcriptread.go addAccountConfigDirs: settle whether a session launched before this change on a named account's directory, such as ~/.claude-work, is still found by CarryTranscript, CheckResume, the live readers and LocateSessions, against the Goal's D4 point on the account.json config_dir of such a session."
  - "Declarations of the beam account key and of the account values default and auto across internal/runprofile, internal/beamsetting, internal/boardengine, internal/boardcli and internal/shuttleengine/claudeengine: settle whether each is one named constant declared once, per PATTERN-code-conventions, and whether the change introduces an import cycle."
  - "internal/boardcli/cli.go storeVerbs upsert Long help, run_settings field: settle whether the listed per-task keys match beamsetting.TaskKeys."
---

Focus follows the round-1 findings that remain open; the review still covers the whole range.
