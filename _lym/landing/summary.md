# Study each run role's setup context by source and rank the cuts

Adds the study `docs/research/tokens/setup-context-2026-12-09/report.md` with its script `setup.py`,
and lists it in `docs/research/README.md` with status `open`.
No code or config changes.

## What the study finds

A run session's setup context, what it holds when its own work starts, is split by source for every run role of the loomyard hub,
over the week's 3,926 run sessions in 407 runs.

- A run's sessions hold about 280k tokens of setup between them: 9.6 sessions per run, each 19k to 51k.
  The launch is 15.1k in every role; skills add 2.3k to 10.7k and the prompt file 2.3k to 25.6k.
- The Code-Review bouncer judge holds the most setup per run, 42k, more than the writer's 41k.
  Its prompt file is 17.8k tokens for a 6-turn session: 6.9k is the whole Code-Review rubric and 5.7k the PATTERN index.
- Thirteen cuts are ranked by tokens saved per run, each with what a role could lose.
  The largest are: dropping the `Agent` tool from the eleven roles that never call it, 19.5k, if its listing goes with it;
  the rubric's reviewer detail out of the bouncer seed and judge, 12.8k;
  five agent types no run uses out of the agent listing, 7.1k;
  the PATTERN index out of the judge, 6.8k;
  and the `ListAgents` tool, which no run session called, 6.4k.
- Ranks 2 to 13 sum to about 54k tokens per run, a fifth of the setup,
  and about $104 a week at list price, 1.9% of the week's spend:
  setup tokens are mostly cache reads once written, so a cut saves less than its token share suggests.
- Unused skills are few: only the bouncer passes load a skill, `scribe:prose`, that governs little of what they write.

## Design decisions

- The per-source split reads the setup turns of the newest two sessions per role from the recorded transcripts,
  the most the study's scope allows; no session was started for it.
  Step totals are each request's measured input tokens, and sources share a step's tokens in proportion to characters.
- The tallies of turns, tool calls, parent posts and extra skill loads count every run session of the window,
  since two sessions per role cannot show that a role never calls a tool.
  They read tool names and commands only, not requests.
- Cuts that drop a tool for some roles are ranked with the note that they break the rule that every agent keeps the same tool set,
  and the cuts that keep that rule are summed apart.
- No cut was tried in a launch, and no bench of output quality ran; the report names each untested assumption.

## Merge danger

**Door:** two-way
**Blast radius:** docs
