# Give TestReview_RealGitHub a fixture PR no lyt run owns

`prreview-fixture-own-branch` · Task · bug, gate, testkit · starting · Worktree-Create

Depends on: [`arras-drop-parent-align`](design-arras-drop-parent-align.md)

## Seen

`internal/prreview`'s `TestReview_RealGitHub` (tier 4) reads PR #2 on `Knatte18/lym-test`, whose head branch is `dummy-r2-greet`.
That branch belongs to the lyt run of the same slug.
On 2026-12-15 `lym batten cancel dummy-r2-greet --remove` on lyt closed the PR and deleted the branch,
and the next gate of an unrelated ly run (tent-bolt-git-via-broker, at Finalize) failed on it.
The orch pushed the branch back at 536f1b90ad1a and reopened the PR by hand.

## Idea

Point the test at a PR whose branch no lym run owns, named so that no run slug can take it (such as `fixture/prreview`),
and say in the test which repository and PR it needs and how to restore them.
