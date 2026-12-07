## Goal

```markdown
Imported from [issue #413](https://github.com/Knatte18/loomyard/issues/413).

## What happened

An agent's session was anchored at the weft worktree while the code lived in the sibling code worktree.
The lym verbs disagreed on which directory they run from:

- `lym creel post` refused from any directory but the session's anchor.
- `lym loom fmt` run from the weft refused the code files as outside the worktree.
- `lym loom lint-comments` run from the weft either refused the code files that way or linted the weft against a base it does not hold.

Running `lym loom fmt` and `lym loom lint-comments` through `env -C <code worktree>` worked.

## Why it is abnormal

Nothing in the agent's prompt says which verb wants which directory, so the agent learns it from refusals.

## What to do

Either let `lym loom fmt` and `lym loom lint-comments` resolve the code worktree from a weft anchor,
or state in the prompt which directory each verb runs from.
A refusal from these verbs could also name the directory to run from.

Provenance: task `ts-lossy-files`, note `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - cwd-resolution-background-loosened-unapproved (class decision, severity MEDIUM, open in rounds 1)
  - fmt-caller-cwd-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-effc70 -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 1 at Code-Bouncer of run weft-anchor-verb-dirs: Keep option (a). The loosened PATTERN-cwd-resolution background, the ResolveWithin doc comment and the two docs stand as written, because the board entry's first route (fmt and lint-comments resolve the code worktree from a weft anchor) needs fmt as a ResolveWithin caller, and the new text limits it to rewriting only files its caller names inside the worktree.
<!-- /lym:ruling arbiter-r1-effc70 -->
