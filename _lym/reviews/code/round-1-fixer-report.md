---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A copy under the new anchor that holds its source's content counts as the move's own without its deletion partner, since an undo that restored the source and failed before the clean leaves such a lone copy and removing it loses nothing. Content is compared by the blob git would stage, not by raw bytes, so line-ending conversion does not refuse a plain killed move."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "A staged addition or rename counts as the move's own by its content alone, not by a partner deletion: one that holds HEAD's content at its source loses nothing when restored. A deletion under the old anchor counts only beside such a copy, as proposed. No index blob read was needed, since a clean worktree column means the file equals the index."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## What changed

- **F1** (`41581462b`): the study's preamble and its index entry name the seven fixed faults and the five open ones.
- **F2, F5** (`ea0327d52`): `fabriccore.MoveChange` carries `SameAsSource`, and `UnaccountedMoveChanges` judges leftovers by it.
  The engine fills it through the new `gitrepo.Repo.HashFile`, added to the gitrepo boundary list.
- **F3** (`00781c9e6`): the row points the board branch's upstream at a branch origin lacks and asserts the tip-read error.
- **F4** (`e14c5bcde`): `TestCommand_Anchor` drives a killed move, with one record left staged and one unstaged, through the refusal and the finishing re-run.
- **F6, F7** (`5c61baa8f`): `DropLocal` checks the tip before it removes untracked files, and tags a commit the reset moved off, read from `ORIG_HEAD`.
  `restoreReplayTip` moved to `originreconcilemoves.go`, and the length entry of `destroy.go` dropped to 2956.
  `ORIG_HEAD` is per worktree: checked in a throwaway linked worktree, and go-git maps the name to the worktree's git directory.
- **F8** (`b530d2e61`): the test is renamed and its comment reworded.
- Self-check fixes: `457146d7a`, `ebb2e89d5`, `d5827c51e`.

Tiers 0 and 1 over `fabriccore`, `fabricengine`, `fabriccli`, `gitrepo` and `cmd/lym` passed after the last change: 3186 passed, 0 failed.

### Red checks

- `TestAnchorRules/UnaccountedMoveChanges`: ignoring `SameAsSource` failed the rows for other content and no source.
  Disabling the deletion rule failed the rows for a deletion beside its copy.
- `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection`: returning no candidates on a failed tip read failed the board-tip row with a nil error.
- `TestCommand_Anchor`: without the refusal call, the verb exited 0 over the file written after the kill.
  Without filling `SameAsSource`, the refusal listed the move's own leftovers.
- `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip`: without the late tag the last step returned a nil error.
  Without the second tip read the first step failed, the commit having been moved off the branch.

## Self-check

- fix-code-correctness, LOW, a tracked link is refused on resume: fixed (`ebb2e89d5`), with no test, since no writer was found that puts a link there.
- fix-code-correctness, LOW, `commits_dropped` omits the late commit: fixed.
- fix-code-correctness, LOW, no test fails without the early check or the late tag: fixed.
  The test needs two tip reads and reaches the late tag; no test pins that the first read comes before the file removals.
- fix-code-correctness, LOW, the `DropLocal` doc claims too much: fixed, the sentence now states only the window it covers.
- fix-code-consistency, LOW, `commits_dropped` omits the late commit: fixed.
- fix-code-consistency, LOW, the file header of `originreconcilemoves.go` is stale: fixed.
- fix-code-consistency, LOW, the hook comments are stale: fixed; the hook now runs after each tip read and is renamed to say so.
- fix-code-consistency, LOW, the anchor test's doc omits the resume: fixed-differently, the doc names it and the subtest group name is unchanged.
- fix-proposal, MEDIUM, no test fails if a later guard breaks: fixed.
- fix-proposal, LOW, `commits_dropped` omits the late commit: fixed.
- fix-proposal, LOW, the hook comments are stale: fixed.

## Disputed

## Deferred

## Rulings
