---
round: 3
focus:
  - "internal/reedcli/cli.go and internal/areacli/hostexits.go: does every name of the attach host form (command word, verb, the --hub, --hub-key and --worktree flags) have one declaration, with the other package referencing it? In particular, does the reed group's Use and the pre-run's skip comparison take areacli.HostAttachCommand rather than a literal \"reed\"?"
---

The focus asks one question, about the single declaration of the attach host form's names across `areacli` and `reedcli`.
