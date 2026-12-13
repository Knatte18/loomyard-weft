# Count fork and subagent spend under its own role in the cost report

A session's usage record folded every fork and subagent transcript into one set of figures,
so `lym report cost` could not show what they cost apart from the session that spawned them.

The record now holds a `forks` list, one entry per subagent transcript that carries usage,
with its id, role, model, token counts, `cost_usd`, and a per-model list when it ran on more than one model.
The role is the session's role with `-fork`, or with `-subagent` for a subagent started with a fresh context.
A session with no role gives `fork` or `subagent`.

In the cost report's splits by role and by role and model, each listed entry counts under its own role,
and the session's role keeps the remainder.

## Design decisions

- The record's top-level counts, `cost_usd` and `models` list still include the forks and subagents.
  `forks` is a breakdown of those figures, not an addition to them.
- A record without `forks` counts wholly under its session's role,
  so a report window that spans older records mixes both attributions.
  `forks` is also absent when the transcripts could not be read.
- A transcript counts as a fresh subagent's only when its `.meta.json` names a non-fork agent type and does not flag a fork.
  A missing or unparseable `.meta.json` makes it a fork.
- The split takes each model's fork tokens and cost out of the session's figures for that model.
  A model that only forks ran on gives the session's role nothing.
  The session's remainder on a model is unpriced when the model's total, or any fork's cost on it, is unknown.
- The record's `model` is still the one most of the main transcript's messages ran on.
  When the main transcript carries no usage, it is now taken from all the messages, which are then the forks'.

## To check by hand

- The merge door: the stored usage record (`internal/shedrun/usage.go`) gains a `forks` key and other binaries read it,
  so a revert does not remove the key from records already written.
  Confirm the one-way call below.

## Merge danger

**Door:** one-way
**Blast radius:** usage
