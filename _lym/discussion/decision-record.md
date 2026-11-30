## Goal

```markdown
Seen while updating the opening of `docs/overview.md` and the `lym loom --help` text, and left as they are:

- The execution-stack section of `docs/overview.md` says shuttle runs Claude and that another engine is no priority, while Codex is a registered engine.
- `lym loom run --help` lists the rows that spawn an agent and leaves out `Webster`.
- `lym --help` calls `lym` the CLI for a task tracker.
- Comments in `internal/loomcli` and `internal/shedrecipe` still name a `Publish` row.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - publish-row-comments-left-in-tests (class scope, severity MEDIUM, open in rounds 1)
  - wiring-comment-omits-parentalign-eager-fabric (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
