```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 and F2 fixes agree with their surroundings and cover their sets.

Findings whose set I left unchecked: none. F1's search for copy-back wording turned up no further user-facing place that needs the bound, and F2's claim sits in the one bullet the fix rewrote.

1. **LOW**, `docs/gate-farm.md`, the added sentence "A write to a git-ignored path neither comes back nor shows in that stderr line".
   "That stderr line" points back to the only stderr line named so far, the one listing the files copied back. The review asked for the dropped line, which the next sentence introduces ("A stderr line, also a cause of the call, names or counts what was dropped"). A reader can conclude that an ignored write may still show in the dropped line. Wording such as "nor shows in any stderr line" fixes it.

2. **LOW**, the three added bound sentences ("git-ignored" / "ignored paths") in `internal/gaterun/doc.go`, `internal/gatecli/farmdoc.go` and `docs/gate-farm.md`.
   The farm's set of dropped paths is wider than what git treats as ignored in the caller's worktree. A tracked file that matches an ignore pattern (force-added) is not git-ignored there. The farm tree's repository tracks no file (`internal/gaterun/doc.go`: "since its tree's repository tracks no file"), so `ls-files --exclude-standard` there treats the file as ignored, and a write to it is dropped unnamed. The adjacent "not ignored, come back" wording does not tell the reader this. One clause, "including a tracked file that an ignore pattern matches", would cover it. `git ls-files -ci --exclude-standard` printed no such file in this repository, but `lym gate test` also runs on other repositories. I did not run a test of this case.

Tool calls:
- `git grep` for copy-back and ignore wording: my context held only the three edited places, not other sites.
- `git grep` for the farm's exclude handling: needed to know how the farm tree decides what is ignored.
- `git ls-files -ci` plus a grep for `InitEmpty`: needed to see whether tracked-ignored files exist here (the grep path did not exist and returned nothing).

No throwaway repositories created.
