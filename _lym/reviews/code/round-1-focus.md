---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountregistry.go: does the seed run once only when no record exists, treat a present empty record as seeded, skip a directory resolving to ~/.claude, and does register create the directory and link only absent entries without replacing any, refusing a ~/.claude-resolving number (D2)?"
  - "internal/shuttleengine/claudeengine/accountregistry.go and lymdirs/dirs.go: is the registry written only under its lock through internal/state, named only by lymdirs, and read tolerantly of unknown keys (PATTERN-lym-files, PATTERN-tolerant-records)?"
  - "internal/shuttleengine/claudeengine/accountconfig.go, accountmigrate.go, config.go, configengine/layers.go: does claude.registered_accounts retire as a key the machine layer still admits, read as absent with the unset-command warning, does the older accounts migration write the registry and seed no usage, and is the pick's threshold check fully removed with no dangling reader?"
  - "accountrow.go and the usage readers: does an account file row or usage record naming `default` read as no row or no record on every read path?"
  - "internal/claudecli/machine.go and cli.go: does login skip the login check while run keeps it, does the child get CLAUDE_CONFIG_DIR, is it logged and waited on, does a non-terminal stdin with no account refuse naming the forms that pass one, and does every new refusal name its way forward (PATTERN-child-processes, PATTERN-refusal-way-forward)? Does passing words after `--` reach claude, and is the letter form resolved through the hub while a number needs only the registry?"
  - "internal/desktoplauncher and machinecli/start.go: does `lym-account-<n>` take the same per-platform form as hub launchers running `lym claude login <n>`, and does machine-start upkeep add missing account launchers, remove unregistered ones, and never remove a hub launcher or an account launcher by the gone-hub match?"
  - "internal/shuttleengine/accountkeeper.go and claudeengine/accountkeeper.go: are the registry methods and operator launch reached only through the shuttleengine account capability (PATTERN-shuttle-provider-seam), and does the diff stay within the packages and scope the record lists, with nothing from D1, D3, D8 or D9 beyond the threshold removal?"
  - "docs/reference/claude-accounts.md, docs/overview.md and package doc.go files: do they match the new behavior, and do they avoid naming the tooling that wrote the change?"
  - "Tests: the changed tests that previously read per-hub registered_accounts must not have loosened any assertion at the review base; check for duplicated coverage and per-helper tests the public surface already covers, and that the tier0 and tier1 acceptance criteria each have a test."
  - "The change description's Merge danger door and blast radius against the diff: the registry is a new machine-wide record, a config key retires, and launchers are written to the desktop."
---

Focus follows the three decisions (D2, D4, D5) and the constraints list in the decision record.
