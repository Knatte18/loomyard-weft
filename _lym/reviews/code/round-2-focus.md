---
round: 2
focus:
  - "In internal/farmserve (restart_linux.go `restartAs`, serve.go `Run` and `serveHeld`, update.go `swap` and `restorePrevious`): on a farm still running the separate lymfarm program, follow an update to lym whose swapped start fails its probes. Does the argv used to restart run both the update's lym and the restored lymfarm binary, and does the restart also still work for a lym-to-lym update?"
  - "In cmd/lym (farm.go `farmModeArgs`, main.go dispatch order and package doc): which argv forms run as farm modes, is each form a farm still running lymfarm uses (bare `serve`, bare `--probe`) covered by a test, and do the doc comments and pattern/PATTERN-cli-cobra.md agree with the code?"
  - "In tools/deploy/main.go `lymProgram` and tools/deploy/main_test.go (`TestBuildCommand_ProductionLymLinksStatically`, row `DevLym`): the farm server is now the hub's own lym, where the separate lymfarm was built with CGO_ENABLED=0 for dev and production alike. Does the diff, with any ruling in the decision record, settle what a farm does with a dev hub's lym, and do the Loosened-Check trailers and the change description match what is built?"
---

The entries follow the areas this round's findings touch: the rollback on the migration path, the bare argv forms and the static link of the farm server.
