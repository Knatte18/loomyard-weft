---
round: 1
focus:
  - "internal/farmserve/namespace_linux.go `coverWithOwnedCopy`: does a copy end up owned by the uid the run's commands (ssh) execute as, and does it stay readable there? Check the tmpfs mode taken from `info.Mode().Perm()` and the files' modes against what ssh's owner and permission check accepts."
  - "`coverWithOwnedCopy` failure paths: files skipped silently on a stat or read error, a mount that succeeds followed by a failed write or chmod leaving a half-filled tmpfs, and a dir that is a symlink or holds subdirectories or dangling links; do they leave ssh reading a wrong config rather than failing visibly?"
  - "`PrepareRunNamespace` ordering: the owned-copy step runs after the masks and before the mount table is read; does the later read-only remount treat the new tmpfs correctly (`readOnlyRemounts` with `named`), and can a copied dir overlap a masked path or one under /proc?"
  - "Decision record `## Goal`: the call is `ssh -G` reading the system config. Does the change (default step `/etc/ssh/ssh_config.d` only) cover every file ssh includes on the farm, such as `/etc/ssh/ssh_config` itself, and does it make `TestFarmPair` pass in a farm run, as the record's Where section expects, rather than only the new integration test?"
  - "Plumbing of `OwnedCopies` through `cmd/lymfarm/main.go` `-test-owned-copy`, `launch.go` `modeArgs` and `ParseRunnerArgs`: does the flag round-trip from the server's options to the runner's init, and is it applied to the default steps as well as the test steps?"
  - "`internal/farmserve/namespace_integration_linux_test.go` and `namespace_linux_test.go`: does the added test assert ownership and content independently of the code's own logic, and does it avoid duplicating an existing test's coverage?"
  - "Commit message and doc comments (`doc.go`, `launch.go`, `namespace_linux.go`, `main.go`): claims that the diff does not bear out, and the `Root-Cause:` trailer against the defect the diff removes."
---

The diff is one commit touching only `internal/farmserve` and `cmd/lymfarm`.
The decision record holds only the board entry, so the entry is the measuring stick.
