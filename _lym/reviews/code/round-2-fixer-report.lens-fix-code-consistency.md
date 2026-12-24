```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F8, F9 and F10 change set against its siblings, tests, docs and cross-references.

Sets left unchecked: none of the three. For F9, I checked the writers of the claim-row status (`claimFreshStart`, `claimBoardEntry`, batten's `SetBoardStatus`), and all leave a draft task alone. The callers of `planOwnerWrite` and `writeOwners` are all updated. No other wording about what the cancel leaves (F10) contradicts the new message.

Findings:

1. LOW: the `OwnerWrite` type comment in `internal/boardengine/ownerset.go`.
   It still reads "reports the entries an owner write recorded, and those that another owner keeps".
   F9 added the `Drafts` field, so the type now also reports the draft tasks a claim left alone.

2. LOW: the file header of `internal/battencli/commitstatus.go`, around lines 10-13.
   It says a transition at any row before Run-Shed "first writes `<FSM state> · <row>` on the task's board entry".
   After F9, the Worktree-Create row leaves a draft task unwritten. The `SetBoardStatus` field comment and the `battenCommitStatusDeps` docstring say so, but the header does not.

3. LOW: `docs/overview.md:2247-2248`.
   "A start claims its board entry before it makes a worktree, and gives way when the task was set to `draft` before that claim."
   After F9, the start also gives way at the Worktree-Create row's second claim, when a draft from another machine arrives with that claim's pull. The doc names only the first claim, while `_lym/landing/summary.md` now describes both.

Extra tool calls (4):
- grep for "draft" lines about start, claim or cancel in docs and batten packages: my context had no docs text.
- grep for `SetRunStatus`, the Worktree-Create name and board-write wording: needed the full list of status writers and the docs that mention them.
- grep for claim wording in a batten package doc, plus `docs/overview.md` lines 2243-2251: the first file does not exist, and the overview lines were only partly shown before.
- grep for a `// Package battencli` file: it found none and fell through to an unrelated repository-wide match, so it added nothing.
