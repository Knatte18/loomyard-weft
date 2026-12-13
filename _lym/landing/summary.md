# Record each fork's usage apart and split its cost under its own role

A session's usage record tallied every fork and subagent transcript into the session's one total,
so the cost report could not show what a reviewer's or writer's in-session forks cost apart from the session itself.

## What changes

- **Transcript read** (`internal/shuttleengine`, `internal/shuttleengine/claudeengine`):
  `TranscriptRead` gains `FreshSubagent`.
  Claude's `ReadSession` sets it on a subagent transcript whose `.meta.json` names a non-fork subagent type and does not flag a fork,
  the same evidence the fork audit already used; that predicate is now one function, `isFreshSubagent`, shared by both.
- **Session usage record** (`internal/shedrun`, `internal/shedadapters`):
  `SessionUsageRecord` gains a `forks` list of `ForkUsage` entries, one per fork or subagent transcript that carries usage.
  Each entry holds the transcript id, its four token counts, its `cost_usd`, its dominant model, a models list when it ran on several,
  and a role: the session's role with `-fork`, or with `-subagent` for a subagent started with a fresh context (`shedrun.SubagentRole`).
  The record's top-level counts, cost and models list still include the forks, so every existing figure read from them is unchanged.
  The list is absent when the record falls back to the counts shuttle read.
- **Cost report split** (`internal/reportengine`, `internal/reportcli`):
  the split by role and by role and model counts each listed fork under its own role,
  and keeps under the session's role, per model, what is left once the forks' parts are taken out.
  A model only the forks ran on gives the session's role no part, judged by the forks' tokens equalling the model's.
  The remainder's cost is unknown when the model's cost or any fork's cost on that model is unknown.
  A record without `forks` counts wholly under its role, as before.
  The cells and the per-model split keep their figures.

## Design decisions

- The session's own share is derived by subtracting its forks from the forks-included totals, rather than recorded as a third set of figures,
  so the record carries no redundant totals that could disagree.
- A fork transcript with no usage-carrying message gets no entry.
- `docs/overview.md`, the `reportengine` and `claudeengine` package docs and the `lym report cost` help text describe the new split.

## Tests

- `TestReadSession` gains a row: a subagent whose meta names `general-purpose` reads as a fresh subagent, one with no meta as a fork.
- `TestRecordSessionUsage`'s fork row now covers a fork, a multi-model fresh subagent and a fork with no usage, with the totals still forks-included.
- `TestComputeCostSplitsSpendByRoleAndModel` gains a run with listed forks: the fork roles, the session role's remainder,
  no session part on a model only forks ran on, and an unknown session cost leaving its remainder unpriced while the fork's known cost still adds.

## Merge danger

**Door:** two-way
**Blast radius:** usage
