## Goal

```markdown
## The change

Make ranks 3 and 9 of `docs/research/tokens/setup-context-2026-12-09/report.md` (section 6), which `setup-context-cuts` left out until one launch checked their mechanisms:

- Rank 3: every run session's settings deny, under `permissions.deny`, each agent type its role never uses, such as `Agent(Explore)` and `Agent(Plan)`,
  so the Agent tool stops listing them.
- Rank 9: every run session's settings set `includeGitInstructions` to false, so the system prompt carries no git status block.

Update the study's outcome and its entry in `docs/research/README.md` to name ranks 3 and 9 as made.

## Checked (operator, 2026-12-10)

The operator launched Claude Code in a directory whose `.claude/settings.json` held
`"includeGitInstructions": false` and `"permissions": {"deny": ["Agent(Explore)", "Agent(Plan)"]}`.
The session reported no gitStatus block, and its Agent tool listed claude, claude-code-guide, general-purpose, statusline-setup and web-fetch,
without Explore and Plan. Both mechanisms work.
```

## Scope

## Decisions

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

<!-- lym:ruling arbiter-r1-f49759 -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 1 at Code-Bouncer of run setup-context-cu-followup-303c9b: Keep the git-status and agent-type cuts in every session but the orch's, opened hub sessions included, the same line the scope draws for auto-memory. No opened session's role uses a denied agent type, so the change stays as it is.
<!-- /lym:ruling arbiter-r1-f49759 -->
