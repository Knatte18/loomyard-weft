```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F2, F4–F11).

One finding.

**LOW. F8's restart, `endUnfrozenShell` with `start` in `internal/gitexec/runner.go`: a refused mid-step restart leaves the runner broken for the rest of the step.**

- **Case:** a host merge step runs on the unfrozen shell. A `git_check` start then registers, so the next `Run` ends that shell and starts another under the freeze verb. The verb refuses, for example because the session holds a git lock at that moment or the hold times out.
- **Effect:** `start` stores the `runnerStartError` in `r.broken`, so every later git of the `HostGit` fails, including any cleanup after the failed one, even once the lock is gone. A refused start ran no git, and per-git `RunWrapped` refused only that one call.
- **Also reached by:** the restart after `Suspend` in `lockHostRecords`, which is also mid-step.
- **Evidence:** `start()` sets `r.broken` on any `startOnce` error, `*FreezeRefusedError` included. `Run`'s doc says "A shell that cannot start, or that ended unasked, fails every later Run."
- **Limit:** `ResetMoving`'s and the records pull's undo go through `h.store`, not the runner, so they are unaffected.
- **Possible change:** do not store a freeze refusal in `r.broken`, so the next `Run` tries the start again.

I built no breaking case for the other proposals as carried out.

Tool calls:
- One `grep` of `internal/websterengine/gitwrap.go` for `Runner.Run` callers that could pass an empty `cwd` (F7), and of `internal` for direct `*gitexec.GitError` type assertions that F6's wrapping would break. My context held neither, and neither turned up a problem.
