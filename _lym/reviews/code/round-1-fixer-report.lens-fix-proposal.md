```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1, F2 and F3 as the fixer carried them out.

**MEDIUM**: `pattern/PATTERN-lym-files.md`, session-directory bullet under `## Temp root`. The replacement example "such as the temp directory of a confined `lym machine restore-bytes` run" does not fit its own sentence.

- The sentence says a session directory "is for a process that outlives its starter and so holds no run directory's lock".
- The restore is started and waited for (`internal/restorebytes/measure.go:134` `cmd.Start()`, `:137` `cmd.Wait()`), so it does not outlive its starter.
- `internal/machinecli/restorebytes.go:176` uses `lymtemp.SessionDir(root.Path(), runDir)` for the `TMPDIR` it hands that child (`measure.go:125`).
- It is now the only production caller of `lymtemp.SessionDir`, so the review's proposal to replace the example left no caller that matches the stated purpose.
- A sound wording names the directory as the `TMPDIR` handed to a child, or drops the example. The `Rule:` line under `## Temp root` and `internal/lymtemp/doc.go:16` state the same purpose.

I found nothing else against F1, F2 or F3:

- **Hub daemons:** they still refuse to start inside a tent (`internal/hubgeom/hubdaemontent.go`).
- **Test binaries:** they unset `LYM_TENTED` (`internal/testkit/testmain/main.go:490`), so removing the inside-a-tent branch and its two subtests breaks no test run from a tented session.

Throwaway repositories created: none.

Tool calls:
- `hubdaemontent.go`, `restorebytes.go`, `lymtemp/doc.go` and `testmain/main.go`: none of these was in my context.
- Grep of `TempDir` in `internal/restorebytes` and of `SessionDir(` callers: how the session directory is used was not in my context.
- Grep of start and wait in `measure.go`: the earlier grep did not show whether the restore is waited on.
