## Goal

```markdown
## What was seen (operator, 2026-12-09)

The operator runs LoomYard on two Claude Max subscriptions and uses up both within a week.
Nobody knows where the spend goes: which hubs, roles, rows, models and kinds of turn take it.
`lym report cost` gives per-run means by recipe and profile, which does not answer that.

## What the study answers

Over the seven days 2026-12-02 to 2026-12-08, on this machine, across every hub:

- The share of spend per hub, and outside runs: orch sessions, dobby-spawned agents (triage, tidy, intake, autonomy answerer, arbiter), forks.
- Within runs, the share per row and role: Discussion, writer, Code-Review reviewers, bouncer and arbiter, fixers, Describe, Finalize, drift, gate fixers.
- The share per model and effort, and what moving each role one model step down would save.
- Cache behaviour: the share of input that is cache reads, cache writes and fresh input per role,
  and the cost of context cycles, restarts and cache expiry after idle gaps.
- The ten most expensive sessions, each with what made it expensive: long context, many turns, re-reads, large tool output.
- Fixed overhead: what each run spends before its first code edit (stencils, skills, system prompts, heddle text) in tokens and dollars.

## Method

- Read the Claude Code session transcripts under each account's `projects` directory and the usage records lym keeps;
  `lym report cost`, `timing` and `convergence` give run attribution.
- Price tokens at the API list price per model, stating it is an equivalent, since a subscription bills no dollars.
- Cap: one pass over the seven-day window, no repeats; no agent session is started for the study beyond the run's own.
- The report goes in `docs/research/`, with a ranked list of the five changes that would save the most, each with its estimated share.
- No code change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - compaction-counts-ignore-window-and-copies (class design, severity MEDIUM, open in rounds 1)
  - run-start-filter-never-excludes (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
