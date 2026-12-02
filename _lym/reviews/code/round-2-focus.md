---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/accountmigrate.go, migrateRetiredAccounts and loadAccountConfig: settle whether every read of the machine layer file goes through configengine, whether the lock is taken before the read, and whether each key name in a message is rendered by the package's keyName helper from a named constant."
  - "migrateRetiredAccounts step order: settle whether a failure in any step leaves the machine file in a state a later run retries to the same result, and whether each warning and info line states only what that state shows."
  - "migrateRetiredAccounts when the engine's worktree has no AccountDir (internal/boardcli/cli.go builds such a keeper and calls CheckAccountNumber): settle whether the migration can still discard usage it cannot seed."
  - "Commit messages of the range: settle whether the migration's placement in claudeengine rather than hubreconcile is covered by a Pattern-Departure trailer naming PATTERN-config-layers with a reason that entry forbids."
  - "internal/shuttleengine/claudeengine/accountpick.go, expiringQuota: settle whether one window's headroom can be ranked as spendable past another window's remaining headroom, and whether a table row pins that case."
  - "Help text and docs the diff leaves stale: internal/claudecli/cli.go accountShowCmd Long, the ShowAccounts doc comment in accountverbs.go, and docs/overview.md's Settings paragraph; settle whether each matches what the verb now prints and writes."
---
