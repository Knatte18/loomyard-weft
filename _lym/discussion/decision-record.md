## Goal

```markdown
## Goal

Take the landing of `test-cut-landing-fabric`, commit `77ef2fb2f` "Move landing and fabric decisions into table-tested pure functions", back out of `main`.

Operator decision (2026-12-22): the task was to cut tests, but it added about 6,100 net production lines and 3,600 net test lines.
It is reverted whole, and the work is redone from the code as it was before.

## Method

- Run `git revert -m 1 --no-commit 77ef2fb2f` when it is a merge commit, else the same without `-m 1`, and commit the result.
- Revert every file of that commit, its docs, guard tests, allowlist entries and file length caps included. Keep nothing of it.
- Change nothing else: no clean-up, no rewording, no new test.

## Conflicts with later landings

`tent-out-1-exits` may land before this task and touches some of the same files.
Where a file it deleted conflicts with the revert, keep the file deleted.
Where both changed a file, take the text from before `77ef2fb2f` and apply that task's own change to it.
The code that task removed must stay removed.

## Done when

- `internal/landingcore` is gone, and nothing names it.
- Against `77ef2fb2f`'s first parent, the files that commit changed differ only by what other landed tasks changed.
- Every gate passes. Where a test cost baseline from that commit stands in the way, change the baseline with its reason, never a test.
```

## Scope

## Decisions

### Added after Discussion (answerer, 2026-12-22): Revert: a second commit reflows the three over-long restored comments; the dated benchmark line stays

Decision: Yes to both, as recommended. (1) Add a second commit that fixes only the comment lines the lint blocks at internal/gitrepo/pull.go:43, internal/pairteardown/claim_test.go:21 and internal/pairteardown/teardown.go:394: a line break in each of the two doc comments, with the wording unchanged, and a shorter //gitexec:raw line in pull.go that stays on one line beside the call and keeps its reason. No code change, and no other line. (2) Leave docs/benchmarks/test-package-cost-ranking.md:37 as it is.

Rationale: (1) 'Change nothing else: no clean-up, no rewording' and 'Every gate passes' cannot both hold while the lint blocks on restored lines. A comment-only fix confined to the blocked lines is the smallest change that meets the gate and leaves the code as it was before 77ef2fb2f, which the Goal asks for. (2) The line already names internal/landingcore at 77ef2fb2f's first parent, in a dated report, and the revert's tree equals that parent. Editing it would break 'Change nothing else' and make the file differ from the parent by something no landed task changed; 'Nothing names it' is read as covering what 77ef2fb2f added. It rests on: Board entry and decision record, Goal: 'It is reverted whole, and the work is redone from the code as it was before.' Method: 'Change nothing else: no clean-up, no rewording, no new test.' Done when: '`internal/landingcore` is gone, and nothing names it.', 'Against `77ef2fb2f`'s first parent, the files that commit changed differ only by what other landed tasks changed.' and 'Every gate passes.'

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-83e0e4 -->
- Ruled by parent on 2026-12-22, on finding F1: Accept the rewording of the two doc comments as committed in 0dcef2050: the meaning is unchanged and the comment lint admits no break in the original words.
<!-- /lym:ruling parent-83e0e4 -->
