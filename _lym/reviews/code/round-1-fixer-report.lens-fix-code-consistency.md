```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings and the sets each finding covers.

Sets left unchecked: none of F1, F3, F7, F8 or F9. F2, F4, F5 and F6 have no set-shaped premise to search.

1. **MEDIUM**: `docs/gate-farm.md`, the finalize paragraph (changed lines 1005-1006).
   - **Changed text:** "So does a run that cannot be sent to any farm, except one whose restore failed or whose dependency files cannot be read."
   - **Problem:** the exception for unreadable dependency files is too broad for Python and TypeScript hubs.
   - **Evidence:** an unreadable `uv.lock` or `package-lock.json` is caught by `LocalCause` (`lymnet/farmcaller/dependencies.go:94-97`). `farmBar` then bars the run (`internal/gatecli/farmroute.go:85`), and `placeRun` runs it on this machine before `placeTier` is reached, also for pinned and finalize calls. `internal/gatecli/farmdoc.go:104-106` says the same.
   - **Scope:** the exception should be limited to the files that are read after the grant, such as a .NET lock or assets file.

2. **LOW**: `lymnet/farmcaller/nugetrestore.go`, the doc comment of `restoreProject`.
   - **Changed behaviour:** the comment still says the function "leaves its restore result current".
   - **Evidence:** with the fix, a project file edited during the restore is deliberately left reading as not restored (`stampRestoreResult`). With a lock file beside the project, no restore result is stamped or even required.

Tool calls:
- grep for "cannot be sent", "never falls back" and "frame cap": which sibling docs state the F1 and F3 behaviour was not in my context.
- grep for restore, workload and audit text in docs and packages: the F8 and F9 twin sites were not in my context.
- grep for `localOnly` and the `docs/gate-farm.md` re-run paragraph: the post-grant fallback sites were not in my context.
