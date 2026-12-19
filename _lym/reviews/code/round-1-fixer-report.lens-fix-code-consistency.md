```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set (fix-code-consistency).

Sets left unchecked: F2 (the board entry's full list of kept-alive processes was not read). F7's set was searched and is not fully covered (findings 2 and 3). F3's set was already enumerated by the fixer's own grep. F1, F4, F5, F6 and F8 are not keyed on a set I needed to rerun.

Findings:

1. **MEDIUM.** Changed text: `runLoopInProcess` with its new `WithCatcher` doc, and the summary's in-process bullets.
   - On Linux an in-process loop has no keeper. A SIGKILL, out-of-memory kill or Go fatal error of the driver still reaches `unmarkedExitCause` (`internal/shedverbs/loopwait.go`, about line 355).
   - It then reports "a kill of the loop and its keeper that no process can catch", naming a process that does not exist.
   - F4's issue states this premise ("it names a keeper that no longer exists"), and the fix marks only goroutine panics.
   - The fixer's red-check output shows that exact text for an in-process loop.
   - The doc comments of `loopExitEvidence` and `unmarkedExitCause` ("the loop and its keeper") are stale the same way.

2. **LOW.** Changed text: the F7 rewording set. These sites under the same key still say the run's loop is a detached process:
   - `internal/shedrun/paths.go:635` ("The detached loop holds it for its whole life").
   - `internal/shedrun/paths.go:646` ("stdout and stderr of the detached loop and its keeper"). This is also wrong for a Go-driven run, whose loop output is not in that file beyond lym's marks and child output.
   - `internal/loomcore/landingreads.go:94,96` ("taken as the run's detached loop"). This is the twin of the reworded `loopLockOwner` comment.

3. **LOW.** Changed text: same set. `pattern/PATTERN-shed-driver.md:75` still reads "The detached loop and its waiter behind `step --until-stop`", while the loop can now run in its waiter's process.

No finding on the summary's regexp statement: the test attributes each allocation to the innermost lym-module frame, so the patterns do count inside the `gatecli` and `boardcli` shares.

Tool calls:
1. Grep for loop-process and keeper mentions across the repository: my context had only the sites the fixer had grepped in `loomcli`, `shedverbs` and `cmd`.
2. Grep for `InProcess` setters, Windows docs and `battencli`/`shedrun` comments: none of those files were in context.
3. Read `PATTERN-shed-driver.md` and `landingreads.go` spans, and grep for `RoleLoop`: not in context.
4. Read the heap attribution function and grep `loomcli/looparm.go`: not in context, and needed to test the summary's F3 claim.

No throwaway repository created.
