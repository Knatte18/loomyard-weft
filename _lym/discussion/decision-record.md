## Goal

```markdown
## What was seen

Every beam today runs its own orch and dobby.
The operator uses a beam for every sub-project, as the umbrella branch its tasks land into,
and must start an extra orch for each, when the prime orch and dobby could drive it.

## Decision (operator, 2026-12-10)

- A beam is either root-driven or self-driven.
  A root-driven beam has no orch or dobby of its own: the prime's orch and dobby drive its tasks,
  which still fork from the beam's branch and land back into it.
- `lym beam create` makes a root-driven beam by default.
  Existing beams stay self-driven.
- A root-driven beam is owned by the machine that owns root, and moves with root.
- `lym adopt <beam>` from another machine turns a root-driven beam into a self-driven one,
  with its own orch and dobby on that machine.
- The prime dobby drives a task only when the nearest self-driven beam above it is root.
  It skips a self-driven beam and everything under it, as it does today.
- The board shows which beams are root-driven and which are self-driven, in `lym board list --text`,
  `lym board get` and the rendered README.
- The prime's VS Code workspace shows a root-driven beam's worktree.
- Add both terms to the glossary under **beam**.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - describer-skips-root-driven-beams (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
