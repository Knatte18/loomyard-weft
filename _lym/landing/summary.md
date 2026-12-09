# Study one week of Claude spend by hub, row, role, model and cache

Adds the study `docs/research/tokens/spend-2026-12-02/report.md`, the script `spend.py` beside it that produces every table,
and its entry in `docs/research/README.md` under tokens.
No code or config changes.

The study prices every Claude Code message on this machine dated 2026-12-02 to 2026-12-08, across all hubs and config directories,
at the API list price, as an equivalent since a subscription bills no dollars.
Its findings:

- The week cost $5,594.76; runs are 93.1%, hub orchs 6.2%, hub agents 0.6%. The loomyard hub is 93.7%.
- Code-Review is 43.7% of all spend (reviewers 26.0%, fixers 14.3%); the writer is 33.5%. Forks and subagents are 26.9%.
- Opus is 69.4%; nearly every role runs at medium effort.
- Cache writes are 43.2% of the dollars from 5.9% of the prompt tokens; cache reads 30.8%, output 26.0%.
- The first-spawned fork of each fan misses the parent's cache and writes its whole context again: $344.77, 6.2%.
- Each run session spends about 29k tokens on fixed text (system prompt, tools, instruction files, skills, prompt file);
  setup turns and re-reading that text cost $730.91, 13.1%.
- Idle gaps past the five-minute cache lifetime re-write context for $178.28 in all, mostly in the hub orch.
- The ten dearest sessions are the two hub orch sessions (over 3,000 turns on a 100k context) and darn writers with long contexts,
  large tool output or many forks; together 9.7% of the week.

It ranks five savings: the Code-Review fixer on Haiku (12.0%), the reviewers on Sonnet (10.3%) and the darn writer on Sonnet (8.1%),
all ceilings that assume the same tokens and work;
stopping the first-fork cache miss (6.2%), which costs no quality;
and halving the skills and prompt-file setup text (about 3.1%).

## Design decisions

- Fable 5.2 has no row in the repository's price table; the script prices it as Fable 5.1, which affects $60.11 of the week.
- A message counts once per message id under the transcript that first carried it, so a fork's copy of its parent's spawning message
  stays with the parent.
- Run attribution beside the sweep is the per-recipe table of the hub's own cost report over the landed runs' usage records,
  quoted in section 3; its window runs a day past the sweep's.
- The cause of the first-fork cache miss is measured on three sampled fans and the week's counts, not established;
  the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
