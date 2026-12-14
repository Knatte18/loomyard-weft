```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set agrees with its surroundings and covers each finding's whole set.

Findings whose set I left unchecked: none.

no findings

- F2: the only timed loops the non-test Go diff adds are in `hubview/run.go`, `viewcli/open.go` and `fabriccli/anchor.go`, and all are covered.
- F3: no action-name literal in `viewcli` repeats a `hubview` constant.
- F4: no `os.DirFS` or unrooted dev-directory read remains.
- F8: the other readers of a slug's process records that I read filter by role, only word a note, or sit outside the view's verbs.
- F16: the only `refusal.html` write left is inside `writeRefusal`.

Tool calls (4):
- Searched the callers of `runproc.List` and `runproc.Owners`; my context showed only some of them (F8).
- Searched the added waits in the diff and the action-name literals; my context lacked the whole diff (F2, F3).
- Read the `fabriccli/doc.go` move paragraph and the other record readers, which my context did not hold (F5, F8); it was one command with several reads.
- Searched the callers of `ownedProcesses`, which my context lacked (F8).

The `git grep` for doc twins and unrooted reads (F4, F5, F16) was a fifth call: it covered `docs`, `pattern` and the three packages, none of which my context held in full.
