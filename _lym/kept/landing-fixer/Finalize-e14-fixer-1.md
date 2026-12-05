verdict: fixed

## Parent changes

## Fixes

- c17f2c36d — fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/orchcli/start.go` had grown to 1065 lines, past its ratchet entry of 1054, and is back to 1054. The decision on rereading the role (a role file modified after launch, or a recorded phase inside a clear, resume or compaction cycle) moves out of `start.go` into `orchengine.RenderRestartPromptFor` in `internal/orchengine/prompt.go`. `resumeOrch` now takes the recorded state, `RoleFilesChangedSince` becomes unexported because the new function is its only caller, and behaviour is unchanged. Tier 2 on `./cmd/lym ./internal/orchcli ./internal/orchengine` passed (1297 passed, 0 failed), and tier 0 on `./internal/orchcli ./internal/orchengine` passed (723 passed, 0 failed).
