# Timing report splits review out of webster and counts waiting batches

`lym report timing` counted code review, the Drift rows and the change description under the `webster` phase,
and it counted a batch the implementer recorded `waiting` as active time.
`docs/research/implementer-time-breakdown.md` found both:
over seven jacquard runs the reported `webster` median was 150.7 min against a median implementer row of 82.9 min,
and one run's 506 min of waiting on operator probes showed as active implementer time.

## What changes

- **Phases.** In a tapestry or jacquard run the `webster` phase now holds the implementer row alone (Weave, or the legacy Webster row).
  The Code-Bouncer and Code-Burler rows and Drift-Verify and Drift-Recheck count under `review`,
  and Describe counts under a new `describe` phase.
  The run, median and bucket tables pick up the new phase from the phase list, so the JSON and markdown output gain a `describe` column.
- **Waiting batches.** A new wait kind, `batch_waiting`, covers a batch the implementer recorded waiting on a step or an answer only the run's parent can give.
  The report reads the history of the implementer's state file, `_lym/webster/state.json` or `_lym/weaver/state.json`, at the run's tag or branch tip.
  It reads the commits that changed the file from the run's seed stamp on.
  A commit whose state holds a waiting batch opens a wait, and the file's next commit closes it;
  with no next commit the wait runs to the span's close.
  Like every wait, it comes out of the run's active seconds and is netted against the other kinds and machine sleep.
  A state copy that does not decode is a finding.
- **Supporting API.** `runplan.ParseState` decodes the run-plan part of a committed state copy,
  `runplan.BatchState.WaitsOnParent` holds the waiting rule webster's own check now delegates to,
  and `websterengine.StateRel` names webster's state file the way `weaverengine.StateRel` names Weaver's.

## Design decisions

- The phase key stays `webster`, so existing JSON readers keep their key; only its meaning narrows.
- The darn and hardener tables are unchanged: their Describe row stays under `write`, where their writer's description work already sits.
- A wait closes at the state file's next commit, not at the next commit of any record,
  because the batch stays waiting until begin-batch or recover-batch rewrites its record.
- A run whose tip holds no implementer state file costs one file read and no history walk, so darn and hardener runs walk nothing extra.

## Tests

`TestComputeTiming` gains a row with a landed run whose webster state goes waiting and back,
an in-flight run whose weaver state stays waiting to the snapshot, and an undecodable state copy.
The rows pinning each loom row's phase now expect the review and describe split.

## Merge danger

**Door:** two-way
**Blast radius:** report
