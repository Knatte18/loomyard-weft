```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the reviewer's F1 change to the second `## Design decisions` bullet in `_lym/landing/summary.md`.

no findings

I tried to break the replacement text and could not:
- A project entry is seeded as pawl through Seed-Child (`internal/battencli/wire.go:609-614`).
- `writeRunSettings` hands that recipe to `prepareRunSettings` (`internal/battenshed/seamchild.go`), which takes `Default("pawl")` when the profile is empty, else the task's own settings alone.
- `checkProjectFields` refuses both `profile` and `run_settings` on a project, so "else the hub's own config" holds.
- The only other profile selection I found, in `internal/loomcli/sharedbootstrap.go`, feeds only the usage record.

Tool calls:
1. Read `internal/loomcli/sharedbootstrap.go` around the usage record and grepped for other profile-selection paths: the context showed only single matching lines.
2. Read part of `internal/battenshed/seamchild.go` and grepped for Seed-Child and pawl recipe selection: the context did not show whether a beam's pawl run goes through Seed-Child.
