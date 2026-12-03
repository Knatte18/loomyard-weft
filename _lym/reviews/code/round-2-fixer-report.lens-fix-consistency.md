```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (the `memberMayLand` split, its new test, and the `_lym/landing/summary.md` edits).

1. **MEDIUM**: `_lym/landing/summary.md`, Design decisions, the new bullet "The member-judging reads stop at the first cause… The origin reconcile and the board pull behind the owner read act on the run, so a run already left out must not reach them."
   - The reconcile half is false. A batch member's reconcile seam is `judgeOnlyReconciler` (`internal/loomcli/landingdeps.go:503`, `deps.Reconcile = judgeOnlyReconciler(member, ...)`).
   - Its doc (`landingdeps.go:996-997`) says it "judges the run slug against origin and acts on nothing: it fetches objects into no ref, moves no branch and tears nothing down", and it passes `JudgeOnly: true`.
   - This also disagrees with the code comment "A task branch behind origin would be fast-forwarded by the run's own reconcile first", and with the batch test's assertion that `behind`'s task head is unmoved.
   - The owner read does pull the board (`landingdeps.go:180-182`), but that updates the board, not the run.
   - The true reason for stopping early is that it keeps the old order and short-circuit: no further fetches or board pulls for a run already left out, and no later failing read turns a quiet leave-out into a "could not be judged" warning.

2. **LOW**: `_lym/landing/summary.md`, What changes, the new bullet "…`memberMayLand` decides from facts about a run whether a batch may land it, and a tier 0 table test has a row for each cause."
   - The bullet directly above lists the batch's leave-out causes, including a failed judging read, paused, moved or orphaned after the take, and seams that cannot be built.
   - None of those goes through `memberMayLand` or has a row. They are decided by `judgeMember`'s error return, `stands`/`atEntryHead` and `takeBatch`.
   - "Each cause" should be limited to the causes `memberMayLand` decides.

I found no other disagreement. `landingshed/doc.go` and the docs searched hold no twin description of `judgeMember`. The `landPrefix` comment and the comment on `TestFinalizeQueue_LeavesOutAMember` still agree with the code, and `landingshed` is a valid one-word blast radius.

Tool calls (3 of 6):
- grep for "blast radius" and `judgeMember`/leave-out wording in `internal` and `docs`: my context lacked the field's meaning and any twin docs.
- grep for the `MemberDeps` and `Reconcile` wiring in `internal/loomcli`: my context lacked which reconcile seam a member gets.
- grep of `judgeOnlyReconciler` and the `OwnedElsewhere` wiring in `landingdeps.go`: my context lacked what those seams do.

I created no throwaway repositories.
