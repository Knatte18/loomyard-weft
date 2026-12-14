```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fixes changed.

1. **MEDIUM: F11, `internal/hubview/runaction.go`, `serveEnd`, the `len(ended) == 0` refusal.**
   On Windows every end of an action child now answers "nothing was ended for pid N; way forward: take the end again after the next refresh", and retrying can never succeed.
   Evidence: `ender.end` returns `nil, nil` whenever `e.goos == "windows"` (`internal/runproc/end.go:227-229`), so `EndRecord` always gives an empty list with no error there.
   The answer before the fix (a false "done") was also wrong, but the new way forward names a step that cannot work. Windows needs its own answer, such as `taskkill /PID <pid> /T /F`.

2. **LOW: F4, the `devFiles` comment in `internal/hubview/dev.go` and the `docs/hub-view.md` line "A link that leaves the directory is not followed."**
   `os.Root` also refuses every absolute symlink, including one whose target is inside the dev directory, so the behaviour is stricter than both texts say.
   Evidence: the Go `os.Root` contract states that symbolic links must not be absolute. I did not test it here.

Tool calls:
- grep of `ConfigDirs` in `viewcli/hubs.go`, `hubview/hub.go` and `fabricengine`: needed to see whether F14's `gateslot.LoadConfig(hub.ConfigDirs)` reads the prime's full config stack, which my context did not show (it does).
- grep of `ender.end` in `runproc/end.go` and `shown.BlockedUntil` in `accountadmit.go`: needed for when `EndRecord` returns an empty list and whether the account overview fills `BlockedUntil` (it does), neither of which was in context.

No throwaway repositories created.
