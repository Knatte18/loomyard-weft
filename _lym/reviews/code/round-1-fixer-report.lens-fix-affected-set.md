no findings

- F1: `logcapture.Capture` appears only in `boltreplay_integration_test.go` (serial test) and `spawn_linux_test.go`; nothing parallel touches the logger.
- F6: the three tests alone on a hub assert over `failedPushes`; the remaining `failedPushesOn` calls sit on shared hubs; the tag lists are exact.
- F7: `takeHoldSetterHook` is gone from the repo; both setters pass `func() { runHoldSetterHook(boardDir) }`.

One site not judged: `originreconcile_integration_test.go:741` lists `set-aside/neve/*` on a hub of its own; the review did not name it.

Throwaway repositories created: none.

Tool calls made:
1. Four greps over the boardengine test files and the repo for `logcapture`/`SetOutput`, `failedPushesOn`/`failedPushes`, the hook names and the tag lists; context held no search results for them.
2. A grep for `Parallel()` in `spawn_linux_test.go` and the files that call `logcapture.Capture`; context did not show whether the other capturing file runs in parallel.
