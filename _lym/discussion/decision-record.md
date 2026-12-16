## Goal

```markdown
## Seen

`lym pr review <number>` makes the review pair `pr-<number>` over a pull request's head branch, as `internal/prreview` documents.
On 2026-12-15 its review agent opened as a window beside the prime's orch, not in a session of its own.
The operator wants the review in its own worktree and its own session, as any task's pair has.

A colleague also asked the operator to look at a branch that had no pull request.
lym had no way to do that: `lym pr review` takes only a pull request number.

## Design (operator, 2026-12-16)

A review is a task on the board that runs the `sampler` recipe over a branch origin already holds.

- A task carries a field naming an existing branch on origin, with or without a pull request.
  When its run starts, the pair is made over that branch the way `lym pr review` makes it today,
  through `fabricengine.AddOptions.OriginBranch`:
  the code branch tracks origin's branch at its tip, no branch is forked, and the add pushes nothing.
  The records branch is the hub's own.
  Nothing is ever pushed to the author's code branch, and removal is local, as `lym pr remove` does.
- The task's slug is free of the branch's name.
  A branch name may carry a prefix, such as `hanf/<name>`, and a slash, which a slug cannot hold;
  the slug defaults to the branch name's last segment.
- The review agent is the sampler's agent, in the pair's own reed session, reached with `lym reed attach` from the pair.
  It never opens as a window of the prime's session.
- `lym pr review` takes a pull request number or a branch name, and files and starts such a task.
  A pull request's task body carries the pull request's title and description.
- Sampler's Code-Review perch stays off by default.
  A profile for review tasks may turn it on.
  The perch reviews the diff from the merge-base with the default branch to the branch's tip,
  against the task body: what the operator was asked to review, and the pull request's description when there is one.
- The dobby keeps the pair while origin holds the branch, or while the pull request is open,
  and tears it down locally once neither holds.
- No beam: the review task is a plain pair, not a parent of runs.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-16): The review task replaces lym pr review's pair

Decision: The sampler review task replaces today's review pair: internal/prreview's own pair, its review-pair record and its agent window go. lym pr review stays only as the way to file and start such a task, taking a pull request number or a branch name; a pull request is optional.

Rationale: Operator, 2026-12-16: the new task is general enough to replace lym pr review.

### Added after Discussion (operator, 2026-12-16): The verb is lym review, and lym pr goes

Decision: The verb that files and starts a review task is lym review <branch|pull request number>, since a review needs no pull request. lym pr and its subcommands go. The review task starts at once, ahead of the queue.

Rationale: Operator, 2026-12-16: a verb named pr misnames a review of a branch with no pull request.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F24 (class consistency, severity BLOCKING, open in rounds 2)
  - F25 (class consistency, severity BLOCKING, open in rounds 2)
  - F27 (class decision, severity LOW, open in rounds 2)
  - old-review-pairs-lose-protection (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ca7e5e -->
- Ruled by arbiter on 2026-12-16, on finding F13, at round 1 at Code-Bouncer of run review-branch-own-session: Keep the manual step and add no IsReview fallback on the old pairs.json, as the record's replacement decision and the no-shim rule require. The fixer corrects the Merge danger entry to state everything the ordinary orphan removal does on origin to a pair lym pr review made, the records-branch push under the author's name included, checked against the code.
<!-- /lym:ruling arbiter-r1-ca7e5e -->

<!-- lym:ruling arbiter-r1-9b92b1 -->
- Ruled by arbiter on 2026-12-16, on finding F14, at round 1 at Code-Bouncer of run review-branch-own-session: Accept the gap. The entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it.
  Follow-up work outside the run, filed as the board note review-branch-ow-followup-9b92b1 (Tear down a halted review's pair once its branch is gone).
<!-- /lym:ruling arbiter-r1-9b92b1 -->

<!-- lym:ruling arbiter-r2-72af5d -->
- Ruled by arbiter on 2026-12-16, on finding F27, at round 2 at Code-Bouncer of run review-branch-own-session: Accept the gap, as the round-1 ruling on F14 did. The board entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it. The work is already filed as board note review-branch-ow-followup-9b92b1.
<!-- /lym:ruling arbiter-r2-72af5d -->

<!-- lym:ruling parent-6891be -->
- Ruled by parent on 2026-12-16, on finding F27: Accept the gap: a halted review keeps its pair until resumed or cancelled; teardown of a halted review whose branch is gone is task review-branch-ow-followup-9b92b1
  Follow-up work outside the run, filed as the board note review-branch-ow-followup-9b92b1.
<!-- /lym:ruling parent-6891be -->
