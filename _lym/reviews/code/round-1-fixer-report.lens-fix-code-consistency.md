```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (commit `2acd74d9c` and the `_lym/landing/summary.md` edit).

Findings whose set I left unchecked: none. F1 (callers and prose about the stand-ins) and F2 (callers and doc lines for `stopped`) were both re-searched. F3 names a single site, not a set.

- **MEDIUM**: `pattern/PATTERN-lym-files.md`, the Temp root bullet on session directories: "such as the temp directory of a confined `lym machine restore-bytes` run."
  - The new example does not fit the sentence it illustrates: "It is for a process that outlives its starter and so holds no run directory's lock".
  - The restore process does not outlive its starter. `internal/restorebytes/measure.go:134` calls `cmd.Start()` and line 137 calls `cmd.Wait()`.
  - Its directory comes from `lymtemp.SessionDir(root.Path(), runDir)` (`internal/machinecli/restorebytes.go:176`) and is passed to the child as `TMPDIR` (`measure.go:125`).
  - My searches showed `restorebytes.go` as the remaining `SessionDir` call. The bullet should say what that call uses it for, or drop the example and not claim an outliving process.

I found no other disagreement. The callers of the changed signatures and the docs that described the removed stand-ins or `stopped` agree with the code. The remaining "inside a tent" text is about the session wrap, which the review left alone.

Tool calls:
1. Grep of tenting, shuttle, pattern and doc prose for stand-in and inside-a-tent wording: my context held only part of those files.
2. Grep for leftover `stopped` and `codeRunRefused` wording: needed to confirm the set after the edits.
3. Grep of `PATTERN-tent-exits.md` and other phrasings of the removed behaviour: I had not seen that file.
4. Grep of callers and doc references of the changed symbols: to re-run F1's search after the edits.
5. Read of `internal/machinecli/restorebytes.go` around `SessionDir`: my context held only a few lines, and the new `PATTERN` example rests on it.
6. Grep of `internal/restorebytes` for how the temp directory and the process are used: I had not seen that package.

I created no throwaway repository.
