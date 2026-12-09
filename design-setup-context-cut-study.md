# Rank cuts to run sessions setup context by source

`setup-context-cut-study` · Task · research, stencil, shuttle · running · Friction-Reflect

## What was seen (`docs/research/tokens/spend-2026-12-02/report.md`, section 7)

A run session reaches about 29k prompt tokens before its own work starts:
about 15.3k at launch (system prompt and tool schemas 9.8k, instruction files, hook context, launch message),
about 6.4k of the role's skills (10.4k for the writer, reviewers and fixers),
and about 7.4k of stencil prompt (3k for a reviewer, 15.4k for the writer).
A run holds about 9.6 sessions, each paying it again; the setup and its re-reads cost 13.1 % of the week.
Short sessions pay most: the bouncer runs 7 turns, two thirds of its cost setup.
`docs/research/tokens/startup-context-2026-11-05` cut plugins, skills and the orch role once; its git status block lever is still open.

## What was decided (operator, 2026-12-09)

Cut the setup context of run sessions further.

## Study

- Measure each run role's setup context today by source: system prompt, tool schemas, CLAUDE files, hook context,
  each preloaded skill, the stencil prompt, the git status block.
- For each source, say what the role uses of it, and what can go: a skill the role never needs,
  skill text that restates a stencil, rules no role of that kind acts on, tools the role never calls.
- Read the bouncer, Describe, gate fixers and merge fixers first: their setup share is highest.
- Cap: one pass over today's stencils, skills and launch settings, plus the first request of at most 2 launches per role
  for the roles the report changes; no bench of output quality.
- Report in `docs/research/` the cuts ranked by tokens saved per run, each with what a role could lose.
