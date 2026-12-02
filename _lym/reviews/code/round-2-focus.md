---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/accountregistry.go, RegisterAccount and its link helper: does a failed shared-entry link leave no half-made account directory, and does a retry then behave as a first register?"
  - "internal/shuttleengine/claudeengine/accountregistry.go, RegisterAccount: for an account directory that already exists, are only the shared entries absent from it linked, and is no present entry ever replaced?"
  - "internal/shuttleengine/claudeengine/accountregistry.go, RegisterAccount: is a path that exists but is no directory refused before the registry is updated, as the seed's directory check does?"
  - "internal/shuttleengine/claudeengine/accountswitch.go, SwitchAccount: does a usage limit on a run launched on default write no usage record, and do the doc comment and its test row say so?"
  - "internal/shuttleengine/claudeengine/accountmigrate.go, numberedRetiredAccounts: is an entry whose directory resolves to the default Claude directory skipped, as the seed and register do?"
  - "Docs and comments naming account registration (docs/reference/claude-accounts.md, the Long text of accountRegisterCmd in internal/claudecli/machine.go, claudeengine/doc.go, accountkeeper.go, battencli/accountpick.go, boardcli/doc.go): do they agree with the register behaviour the code has after the fixes?"
---

The round-1 fixes change register's linking behaviour and its failure cleanup, so the fixed code is new text for this round's reviewers.
