```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2, F3 and F4 change set.

Unchecked finding sets: none. F1 is decision-class and was left untouched, so it is outside this change set.

**BLOCKING**: F4, `internal/tenting/hostgit.go:164`, `HostGitStartRefusal` message.
- The edit dropped the space after the semicolon. The literal is now `"way forward: make the machine enforce the layer as before;"+`, followed by `"%s from a host shell ..."`.
- The message therefore prints `as before;<approve line> from a host shell`, gluing the command to the preceding clause. It had the space before the fix.
- Evidence: `git show 28eff536f` has `-...as before; "+` and `+...as before;"+`.
- Change: restore the space, `before; "+`, in a new commit.

No other findings:
- **F2:** `PATTERN-tent-git-writes.md` no longer describes the retry, and the list-item break is restored.
- **F3:** no reference to `TestHostGitStartRefusal` remains in any `.go` or `.md` file. Both production callers of `HostGitStartRefusal` are unaffected.
- **F4 twins:** the searched phrasings of the retry advice turned up no other copy.

Throwaway repositories created: none.

Tool calls:
1. Grepped for leftover retry and replaced-binary wording (F2); my context had only a narrower search.
2. Grepped for references to the removed test and its function (F3) across the whole repository; the earlier search covered only some directories.
3. Grepped for other copies of the missing-layer way forward (F4); this showed the altered line.
4. Ran `git show 28eff536f` to confirm the lost space; my context did not show the committed diff.
