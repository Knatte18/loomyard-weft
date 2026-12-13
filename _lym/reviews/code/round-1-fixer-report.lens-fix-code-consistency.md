```yaml
lens: fix-code-consistency
outcome: reported
```

Task: a consistency check of the F1–F7 fix change set against its sibling callers, tests, docs and cross-references.

Unchecked finding sets: none. For F2, I reran the merge and resolver call sites but did not re-read `finalize.go:1139` or `finalize_batch.go:574`. For F7, I checked only the directory this change adds, not every `lymdirs` constant against the package doc.

1. **LOW**: the doc comment on `TestFinalize_AutorunFiles` in `internal/landingshed/autorun_test.go` states the approval rule without its exception.
   - The text reads: "An approval holds while it lists every autorun file and none of them differs between its head and the task head."
   - `autorunStop` also requires `approval.TaskHead == head` when a listed path is not a regular file, and the table pins that in `ApprovalOfADirectoryPathHaltsAtALaterHead`.
   - The exception was added to the `autorunStop` comment, `landingshed/doc.go` and the verb's help and note, but not to this comment.

I found no other disagreements. The README, `docs/overview.md`, the `autorunfiles` package doc, the `lymdirs` comments and the `PATTERN-lym-files` bullet still agree with the code.

Throwaway repositories created: none.

Extra tool calls:
- `git grep` for autorun mentions in the docs: my context had no current search of them.
- Read `pattern/PATTERN-lym-files.md` lines 101-108: my context did not show the bullet's text.
- `git grep` for the list's consumers and the verb's mentions: my context had no search of them.
- `git grep` for strand-name rules, plus `git show` of `autorunfiles/doc.go`: neither was in context.
- `git grep` for merge and resolver call sites in `landingshed`: my context had no current list of them.
