## Goal

```markdown
Imported from [issue #517](https://github.com/Knatte18/loomyard/issues/517).

## Seen

`lym beam merge-parent <beam>` filed `<beam>-merge-in`. Its run made the right merge commit on its task branch,
a true merge whose parents are the beam's head and the parent branch's head, with a tree equal to the beam's head,
since the parent's new commit only carried changes the beam already held.

The dobby then posted `[dobby notice] <beam>-merge-in: landed as a31394d9d429`,
naming an older merge commit of the beam with the same subject, "Merge main into <beam>", from an earlier merge-in three days before.
The beam branch was not advanced: it stayed on its old head, without the parent in its history,
so `lym beam pr open` kept refusing with the conflict against the parent.
Teardown then deleted the task branch locally and on origin, leaving the merge commit reachable from no branch.

The orch recovered it by pointing a local branch at the merge commit and running `lym fabric merge` from the beam worktree.

## Expected

The landing of a merge-in task advances the beam to the task's merge commit, keeping the parent in the beam's history,
also when the merge's tree equals the beam's head.
It never reports a landing by an older commit found by subject, and it never deletes the task branch before the beam holds its commit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - own-landing-rejected-as-earlier-run (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
