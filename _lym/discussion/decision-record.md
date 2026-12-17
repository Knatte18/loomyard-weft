## Goal

```markdown
## What happened

In a hub whose anchor is a subdirectory of the repository (`src/csharp/NORCE.Models`), a darn writer wrote the change description to
`<worktree root>/_lym/landing/summary.md` instead of `<anchor>/_lym/landing/summary.md`, and committed it.
It removed the file three minutes later in a second commit.
The writer had carried the path in its own handoff as `_lym/landing/summary.md`,
and the next session, working from the repository root, wrote it there.

## Rule

`_lym` and `.lym` live only under the anchor.
When the worktree root is not the anchor, nothing may exist at `<root>/_lym` or `<root>/.lym`.

## What to build

- The shell guard refuses a write, a create or a move to `<root>/_lym` or `<root>/.lym` when the root is not the anchor,
  naming the anchor path as the way forward.
- A commit on a task branch that adds a path under `<root>/_lym` or `<root>/.lym` with the root not the anchor is refused before it lands,
  as a second guard for writes the shell guard cannot see.

How an agent learns its output paths is the task `row-output-paths-from-lym`; this task only guards.

## Tests

Extend the existing shell-guard and commit-guard tests with a hub whose anchor is a subdirectory; no new test file.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class consistency, severity BLOCKING, open in rounds 2)
  - F3 (class decision, severity MEDIUM, open in rounds 2)
  - commit-refusal-implemented-as-finalize-halt (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7770d5 -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 1 at Code-Bouncer of run lym-dir-outside-anchor: Keep the Finalize landing halt in internal/landingshed/straylymdirs.go as the entry's commit guard, tested in the existing autorun_test.go. It refuses an added root _lym/.lym path before it lands on every commit route, while fabriccore.CommitGuard only checks merge state on lym's own commits. No commit-time hook is added.
<!-- /lym:ruling arbiter-r1-7770d5 -->

<!-- lym:ruling arbiter-r2-b81548 -->
- Ruled by arbiter on 2026-12-17, on finding F3, at round 2 at Code-Bouncer of run lym-dir-outside-anchor: Accept the gap, as ruling arbiter-r1-7770d5 already states for round 1's F2. The Finalize landing halt in internal/landingshed/straylymdirs.go is the entry's second guard, tested in the existing autorun_test.go, and fabriccore.CommitGuard and TestCommitGuard stay untouched. No commit-time refusal is added.
<!-- /lym:ruling arbiter-r2-b81548 -->

<!-- lym:ruling parent-074b46 -->
- Ruled by parent on 2026-12-17, on finding F3: Keep the Finalize landing halt in straylymdirs.go as the commit guard, tested in autorun_test.go; no commit-time refusal beside fabriccore.CommitGuard.
<!-- /lym:ruling parent-074b46 -->

<!-- lym:ruling parent-f708fb -->
- Ruled by parent on 2026-12-17, on finding F1: Take the fix: shellguard gets DirNames from its caller in shuttleengine and drops the lymdirs import; PATTERN-leaf-packages stays as it is.
<!-- /lym:ruling parent-f708fb -->
