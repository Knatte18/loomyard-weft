---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: LintCommitRange now reads each changed notebook through gitrepo's new FilteredFileAt, which runs `cat-file --filters HEAD:<path>` after the same TreeHasPath check FileAt makes. TestLintCommitRange_ReadsTheNotebookThroughTheRepositoryFilters commits a stand-in blob under a smudge filter and expects the outputs finding of the expanded notebook. A raw read would give a not-JSON finding there, so the test fails without the fix. FilteredFileAt is pinned in cmd/lym's gitrepo boundary list.
  - id: F2
    status: resolved
    answer: parseNotebook refuses a top-level nbformat below 4 with one error, and holdsOutputs and stripOutputs both go through it. The lint reports that error as the notebook's problem, and the strip returns it. A v4 notebook passes the version check unchanged and reaches the same codeCells and cellHoldsOutputs path as before. TestStripOutputs/Nbformat3_IsAnError pins the strip side.
  - id: F3
    status: resolved
    answer: RunE's error branch now writes output.ErrFields with worktree and stripped, and turns a nil list into an empty one. StripChanged returns the notebooks it already rewrote when a write fails. The Long help states that a failed write still lists them.
  - id: F4
    status: resolved
    answer: WayForward now opens by telling the reader to repair or restore a notebook named as not a notebook's JSON, or as an old nbformat, before the strip command. The command and its --base argument are unchanged, so the round scenario's assertion on them still holds.
  - id: F5
    status: resolved
    answer: The spec at contracts/specs/shed-recipe-spec.md:166-167, the comment at internal/shedrecipe/entries_gate.go:56-57 and the Env.VerifyMergeBase field comment in recipe.go all name the headroom and notebook lints, and all three lints under the darn form. NewVerifyGate sets lintBase to the merge base in the darn form, which matches.
  - id: F6
    status: resolved
    answer: The bullet at pattern/PATTERN-gate-slot.md:73 now says the notebook lint has no self-check verb and names strip-notebooks as its fixer verb. It claims no closure and self-check pairing, and no lint-notebooks verb exists.
  - id: F7
    status: resolved
    answer: The store_test row is now {"lym-notebooks", "agents-file", "## ", true}, the level-only form the lym-shell-directory row uses.
  - id: F8
    status: resolved
    answer: The broken notebook is now work/zbroken.ipynb, so it sorts after work/edited.ipynb in StripChanged's sorted path list. A StripChanged that wrote inside its read loop would rewrite work/edited.ipynb before it failed on work/zbroken.ipynb, and the refused-strip subtest compares work/edited.ipynb with notebookWithOutputs, so the subtest would fail. The lint subtest's expected list and findings[0] check match the new order.
  - id: F9
    status: resolved
    answer: The change description's Merge danger section now reads `**Blast radius:** runs`. That word covers the shipped agents-file entry every session's instructions carry and the verify gate refusal that can stop a run touching a notebook.
---

No finding is raised this round.
Every prior finding is resolved; the reasons are in the `prior` entries above.
`lym gate test ./internal/notebooklint --tier 1` passed on this tree, the filter test and every subtest of the repository walk included.

## Rejected

- The comment on `NewVerifyGate` says both lints run from the merge base when `mergeBase` is non-nil,
  but the gate skips the notebook lint when the merge base it reads is empty.
  That case names no range to lint, the code comment at the skip says so, and it is not BLOCKING, so this incremental round does not raise it.
- The Long help of `strip-notebooks` breaks its lines unevenly around "A failed write".
  That is the layout of help text and changes no behaviour.
- `StripChanged` lists uncommitted files through go-git's worktree status, which applies no clean or smudge filter.
  If go-git then reports every filter-stored notebook as modified,
  the strip could rewrite a notebook the change never touched in a repository that stores notebooks through such a filter.
  This is unverified: I could not drive go-git against a filtered file here.
  The hunk is not one the round-2 fixes changed, so an incremental round does not raise it.
  A later task could check it with a tier1 row in `TestLintCommitRange_ReadsTheNotebookThroughTheRepositoryFilters` that runs `StripChanged`.
