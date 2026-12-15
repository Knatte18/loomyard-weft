## Goal

```markdown
## Seen

`internal/prreview`'s `TestReview_RealGitHub` (tier 4) reads PR #2 on `Knatte18/lym-test`, whose head branch is `dummy-r2-greet`.
That branch belongs to the lyt run of the same slug.
On 2026-12-15 `lym batten cancel dummy-r2-greet --remove` on lyt closed the PR and deleted the branch,
and the next gate of an unrelated ly run (tent-bolt-git-via-broker, at Finalize) failed on it.
The orch pushed the branch back at 536f1b90ad1a and reopened the PR by hand.

## Idea

Point the test at a PR whose branch no lym run owns, named so that no run slug can take it (such as `fixture/prreview`),
and say in the test which repository and PR it needs and how to restore them.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): No bug fixed: the test's fixture moves to PR #6

Decision: The run fixes no bug in lym's code: it repoints TestReview_RealGitHub's fixture, and the changed test passes on the merge base's code by design. The orch made the fixture: branch fixture/prreview on Knatte18/lym-test at 536f1b90ad1a (two commits over main) and PR #6, titled 'Fixture for internal/prreview's real-GitHub test; keep open'. The run repoints the test's constants to PR #6 and states in the test's comments how to restore the branch and the PR.

Rationale: PR #2's branch belonged to a lyt run, so cancelling that run broke an unrelated ly gate; a branch no run slug can take does not.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
