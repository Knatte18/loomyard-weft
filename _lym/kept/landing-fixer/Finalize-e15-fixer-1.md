verdict: fixed

## Parent changes

## Fixes

- 7dab42d36 fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the task's hub event wiring put `internal/creelcli/cli.go` at 1064 lines (ratchet 1058) and `internal/creelengine/verbs.go` at 1634 lines (ratchet 1631). The daemon's log writer, start and engine wiring move to a new `internal/creelcli/daemon.go`, taking `cli.go` to 976 lines, so its ratchet entry is removed. The Slack relay check, `noteRelay` and `relayDownWarning` move into `internal/creelengine/slackpost.go`, taking `verbs.go` to 1599 lines, and its ratchet entry is lowered to 1599. No assertion was loosened. The file-length tests pass in tier 2, and the creelcli and creelengine packages pass in tier 0.
