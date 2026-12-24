---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The flag and the dropped warning are as proposed. As proposed, a fork command that only reads a checked-out branch, or runs outside the target, would halt a round on another worktree's commit. So a ref counts only for a word the call can write, and a checked-out branch counts only for a call run in the target. The derived branch of a worktree add applies only when the add names no commit, since with one git creates no branch from the path."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "A push option such as --mirror counts only when the push reaches a repository that is no throwaway one, by a path or through a remote of a clone of one, not for every non-network destination: otherwise a mirror push between two throwaway repositories charges another session's ref. A fetch or pull counts only for a refspec destination, and a stash call names no ref but that of stash branch, so a variable elsewhere in them charges nothing."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Round 1 fixer report

## Changes

All findings are fixed and committed, none pushed.

- F1, F5, F16: `writesRef` matches a full ref name, a variable in a call run in the target, and a push option that covers the ref; a stash counts only for a stash call run in the target.
- F2: `gitmark.Change` carries `CheckedOut`; only the branch a mark's HEAD names is left out.
- F3: `IsForkSpawn` returns false for a call that carries `agent_id`; the docs of the hook say so.
- F4: `shuttleengine.ScratchDirName` is exported and used by `placementOf`.
- F6: a mark keeps `IndexError` and `TreeError` beside the points it read, and each is listed as uncompared.
- F7, F8, F9, F13: a wrapped, quoted or substituted push, a push that may be here-document text, a push from a scratch directory with no repository the fork made, and a push after a group are warnings.
- F10: every violation's way forward knows of an outside push, and names the changes no fork command accounts for.
- F11: the probed and resumed tables carry the fork target.
- F12: audit warnings come back beside a violation and reach the usage record on failed gates and error exits.
- F14, F17: doc and comment text.
- F15: lens reports beside an output file are no part of the target.

Commits carry one `Loosened-Check:` trailer, for the here-document rows of `TestReadForkCommandsNotesEachPushThatMayLeaveTheThrowawayRepositories`.

Test expectations that changed with the behaviour: the rows `CommitInAnotherWorktree` and `PushOfAForeignCommitToTheBranch` of `TestCompareNamesWhatChangedInTheWorktree` now list the other worktree's branch, and the fork violation row of `TestConcludeHalf` now carries its warning.

Red-checked, each failing with its covered code broken and then restored:

- `TestAuditClusterRound`: the new rows, each ending with no error, an unwanted error or the wrong way forward.
- `TestReadForkCommandsNotesEachPushThatMayLeaveTheThrowawayRepositories`: the new and changed rows, each reading `passes` or `outside` instead of `unplaced`.
- `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`: `fix_warnings` empty.
- `TestCompareNamesWhatChangedInTheWorktree`: the unreadable-tree row fails in `Take`, and the two checked-out rows miss the branch.
- `TestForkAuditNamesOnlyWhatChangedWhileTheForksRan`: the lens report listed as a change.
- `TestHookForkTargetVerbMarksTheTargetOnlyForAFork`: the run directory marked for an `agent_id` input.

No test covers F11, or the review producer's side of F12.

## Self-check

- fix-code-consistency, LOW, the descriptions of `IsForkSpawn` and the hook verb: fixed.
- fix-code-consistency, LOW, the docstring of `auditClusterRound`: fixed.
- fix-proposal, BLOCKING, a fork command that only mentions a checked-out branch halts a round: fixed with own change, as under F2.
- fix-proposal, MEDIUM, a quoted substitution that opens a word passes in silence: fixed.
- fix-code-correctness, MEDIUM, a push or unplaced call from a throwaway repository is charged for a checked-out branch: fixed with the F2 change.
- fix-code-correctness, MEDIUM, `--all`, `--tags` and `--mirror` between throwaway repositories charge unrelated refs: fixed, as under F5.
- fix-code-correctness, MEDIUM, a fetch with an unknown word charges every shared ref: fixed, as under F5.
- fix-code-correctness, LOW, the unknown directory after a group widens what counts as a ref write: fixed for checked-out branches by the F2 change. Another branch or a tag named literally by such a call still counts, as for any call whose repository the audit cannot place.

Two limits remain from these changes. A push option reaching the target through a remote that a fork added to a repository it made with `git init` is not charged. A fork that runs `git checkout -b` or similar with an unknown directory still counts for a branch by name when no worktree holds it.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
