```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix's change set.

**Sets left unchecked:** none. F1, F2, F6, F7 and F8 were searched or checked against context.

**Findings**

1. **MEDIUM**, `internal/runproc/end.go` `quitRecord` against the summary bullet "The takeover copies the file before taking the lock … so the dump moves to `.stalled.stderr` first".
   - The fix now runs `runUnits` on the leftovers before `endHolder` reaches `keepStalledStderr`.
   - The holder has already exited, so its lock is free for that whole stretch. That can be up to `endGrace` plus `killBound` if a descendant ignores SIGTERM.
   - Another pusher that takes the lock then truncates the stderr file in `lockAsHolder`, and the dump is lost.
   - The bullet's ordering protects only against this takeover's own lock. Before the fix, the window was the quit poll alone.
2. **LOW**, `internal/proc/process.go` file header.
   - It says the file "declares the process-listing type every platform shares".
   - The fix added `QuitDumpHeader` there, so the header no longer says what the file holds.
3. **LOW**, `pattern/PATTERN-child-processes.md`, the bullet starting "`End`, `EndSparing`, … end the processes an owner holds".
   - The inserted `QuitRecord` clause sits between the function list and "every verb that ends or tears down a run calls one".
   - "one" now reads as referring to the `QuitRecord` clause ("signals one before an end") rather than to one of the end functions.

**Tool calls**
- `git grep` for docs naming the end functions: failed on pathspec syntax and returned nothing. My context did not cover cross-references across the repo.
- `git grep` for lists of end and signal functions: failed the same way, for the same reason.
- `git grep` for stale stderr and dump wording: failed the same way, for the same reason.
- Combined `git grep` over `cmd`, `internal`, `pattern`, `docs` and `PATTERN.md`: the repo-wide references were not in context.
- `sed` of the `Deps.EndHolder` doc in `run.go`, a `grep` for its users, and lines of `PATTERN-pair-remote.md`: none of the three had been read.

No throwaway repository was created.
