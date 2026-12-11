```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff 282bc4fe3..HEAD (commit 244b85d20).

**List: functions and branches the diff changes**

- None. The diff changes only `PATTERN.md` (one entry line) and `pattern/PATTERN-lym-files.md` (prose). It adds or changes no Go function, branch or error path, so there was no input to trace.

**Findings**

- None under this lens.

Outside this lens: the new general bullet in `pattern/PATTERN-lym-files.md:84-87` speaks for any such directory, but the code only does these things for the reed directory. `tenter.go:295` guards `lymdirs.ReedLaunchDirName` alone, and teardown deletes through `reedengine.RemoveLaunchScriptDir` alone (`lifecycle.go:973`, `pairteardown/reedsession.go:122`), best-effort with a Warn log. That belongs to the affected-set lens or the handler.

Tool calls: none.

No throwaway repositories were created.
