## Goal

```markdown
## Seen

Both findings come from the lyt sandbox trial `area-trial-lyt` (report `docs/research/area-trial-lyt.md`).

- A tented agent ran `lym gate test --gate darn-write ./services/api` once, and the gate refused before any test started.
  The refusal said the start is nested in another tenter start,
  and that the `account` grant covers a token file of the trusted route `anthropic`, `.credentials.json`, with write,
  so lym runs no code of the worktree under it.
  No local gate tier has yet been seen running tests under the tent policy.
- `rm` of two files in `glyph-demo-greet`'s tented session failed with `/bin/sh: bad interpreter: Permission denied` from the rm guard wrapper,
  and `git revert --no-commit` was refused in the same session.
  The source is that run's friction note, `_lym/loom/friction/Darn-Write-2.md` in its weft worktree.

## Idea

- A gate tier a tented agent starts runs the worktree's code under a policy without the agent's `account` write grant,
  so tenter's guard against worktree code beside a writable token file holds and the tier still runs.
  The run finds whether the fix lies in how lym nests the gate's tenter start or in the grants the agent fixture gives.
- Inside the tent, the rm guard wrapper runs: the agent policy grants execute on the interpreter its shebang names,
  or the wrapper needs none.
  The run also finds why `git revert --no-commit` was refused, and grants it when nothing but the tent's policy stops it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - account-unreachable-claim-too-broad (class consistency, severity MEDIUM, open in rounds 1)
  - claude-run-in-tent-not-refused (class design, severity MEDIUM, open in rounds 1)
  - policy-comment-standing-approval (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
