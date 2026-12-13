```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F7 fix change set against its siblings, tests, docs and cross-references.

Unchecked finding sets: none. For F7 I checked only the directory this change adds, not every `lymdirs` constant against the package doc.

1. **MEDIUM**, `internal/landingshed/doc.go`, the approval paragraph after `The approval names its task head and the files listed there.`
   - The text says the approval holds while it lists every autorun file and none differs between the approved head and the task head.
   - `autorunStop` (`internal/landingshed/autorun.go`) now also requires `approval.TaskHead == head` when any listed path is not a regular file (a symlink or nested repository).
   - The fix updated the function comment and the verb's `Long` help with this exception, but not the package doc. As written, the doc states a behaviour the code does not have.

2. **LOW**, `internal/loomcli/autorunapprove.go`, the success envelope's `note`.
   - It still reads `Finalize lands these files as they stand at this head; a later change to any of them needs a new approval`.
   - When a listed path is a symlink or nested repository, any later head needs a new approval, including a merge of the parent with those paths unchanged. The note tells the operator otherwise, and the next halt then says they have not approved the files as they stand.

No other disagreements found:
- The README, `docs/overview.md`, `internal/loomcli/doc.go` and the `PATTERN-lym-files` bullet still agree with the code.
- The F2 landing sites (`mergeParent`, `mergeAndGate`, `failAsCulprit`, `landPrefix`, the parent-side merge) each reach a check or land only a head already checked.

Extra tool calls (no throwaway repositories created):
- `git grep` for autorun mentions outside the verb and `autorun.go`. My context had only the earlier `.md` and partial Go searches. The first command of that call failed on a bad pathspec, and the second gave the Go hits.
- `git grep` for agent-session refusals and the merge and landing call sites. My context had no search of `PATTERN` or the docs for sibling refusal lists.
