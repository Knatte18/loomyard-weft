# Timing report: split out review and describe, count batch waits

`lym report timing` overstated the implementer phase.
The `webster` phase of tapestry and jacquard runs also held code review and the change description,
and the time a batch sat recorded `waiting` on the run's parent counted as active work.
`docs/research/implementer-time-breakdown.md` records both problems.

## What changes in the report

- In tapestry and jacquard runs, `webster` now holds the implementer row alone, including the legacy `Webster` row.
- The Code review rows and the Drift verify and recheck rows move from `webster` to `review`.
- `Describe` moves from `webster` to a new phase, `describe`.
- A new wait kind, `batch_waiting`, covers the stretches a batch of Webster or Weaver was recorded waiting on the parent.
  Like other waits, it comes out of the run's active time.

## Design decisions

- Batch waits are reconstructed from git history: each commit of `_lym/webster/state.json` and `_lym/weaver/state.json`
  on the tip's first-parent history, from the run's seed stamp on.
  A commit holding a waiting batch opens a wait, and the file's next commit closes it.
- When the next copy of Weaver's file records an attempt of a waiting batch begun in between,
  the wait ends at that attempt's start.
  Webster's waits have no such earlier end.
- With no later commit the wait stays open to the span's close.
  A resumed attempt that no commit records yet therefore still counts as waiting.
- Both state files are read when the tip holds either one, so the history of a file the tip no longer holds is not lost.
- A committed state copy that does not decode becomes a finding and opens no wait.
- Where waits overlap, `batch_waiting` is credited after `parent_review`, `escalation` and `halt`,
  and before the landing waits.
- Committed copies are decoded through new `runplan.ParseState` and `weaverengine.ParseState`.
  The waiting predicate moves to `BatchState.WaitsOnParent`.
  New `websterengine.StateRel` replaces `weaverengine`'s private `websterStateRel`.
  `reportengine`'s import allowlist gains `runplan`, `websterengine` and `weaverengine`.

## Merge danger

**Door:** two-way
**Blast radius:** report
