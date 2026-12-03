# Reserve dobby's account room for the run's first session kind and model

Dobby's admission of a task start reserved account room with an empty session kind and model,
so the forecast rated it by the account's own measurements rather than by the session the run starts with.
`AdmitTaskStart` now reserves the kind and model of the first agent session the run will launch:
the row that session runs for, such as `Darn-Write`, and the model that row's model-spec setting resolves to.
This can change which starts an account admits.

The reservation carries no kind or model, as before, in these cases:

- the run may first launch a session whose model no one setting tells, such as a review's, an `llm` driver's,
  or the plan-ahead check of a run with an unlanded dependency;
- that row's model-spec setting is empty or not a string, or names a model of an engine that keeps no accounts;
- the first session cannot be read.
  This is logged and never refuses the start.

## Design decisions

- `loomrecipe.FirstSessionOf` walks the recipe's rows before the run starts, routing each by its block or entry gate.
  A row whose gate does not hold is passed over, and so is a block row.
  For other rows, `shedrecipe.SessionModelKey` and `shedrecipe.StartsWithoutSession` tell what the row's engine launches,
  and an engine neither knows ends the walk with no session.
- For settings and model aliases, the task's run profile and run settings form the local layer,
  and the prime's local files do not count.
  `configengine.Dirs` gains `Local`, a local layer held in memory, for this.
  The tracked config is still read from the prime, for a beam's member too.
- Whether the run passes over Discussion is answered by the stored decision record, not by the `discussed` flag.
- The driver is the child driver the prime's seed of the run records,
  else the `shed.driver_kind` setting, `llm` when unset.
- `shuttleengines.KeepsAccounts` asks the registry whether the resolved engine keeps accounts,
  so `battencli` names no provider.
- The writer rows' model-spec settings are now exported by `darnengine`, `driftengine` and `loomengine`.
- The launch still removes the reservation at its first status line call that carries activity, not at its first call.
  Only launches with activity count in the burn,
  so an earlier removal would drop the session from it until its first activity.

## To check by hand

- Ahead-Check can launch a run's first session (`internal/shedrecipe/sessionrows.go`, `sessionlessStartEngines`):
  a `jacquard` run with an unlanded dependency may launch a check session before Plan-Write.
  The diff reserves no kind or model for such a run; confirm that this settles it.
- A first session that cannot be read must not refuse the task start
  (`internal/battencli/accountpick.go`, `AdmitTaskStart`).
  The diff logs the error and reserves with no kind or model; confirm that this settles it.
- The task's run profile and run settings must count in what is reserved
  (`internal/battencli/accountpick.go`, `firstSessionKindAndModel`).
  The diff lays them in as the local layer; confirm that this settles it.
  The added admission test sets run settings but names no run profile.
- A beam member's worktree forks its records branch from the beam's pair, so its tracked config can differ from the prime's.
  The reservation reads the prime's, and `docs/reference/claude-accounts.md` says settings are read as the task's worktree will.
  No beam member's admission was checked.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
