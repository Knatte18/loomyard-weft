# Implementers name their own batch profile; Weaver runs one card on Haiku

The batch profile used to be chosen in one place, `batcher.active`, and Webster and Weaver both read it.
The template set it to `wide`, a cost estimator built around a Webster fork: the fork inherits the master session's start, plus `orientation` and `batch_growth` for each earlier batch.
A Weaver batch session inherits no start, and every call re-reads the whole session, so its cost grows with batch length.
Under `wide`, Weaver sessions started at 15k tokens and grew to 401k in their first batch, past the 300k budget the estimator is meant to hold (`docs/research/weaver/bench-2026-11-28/report.md`, plan 1).

So the choice now lives with each implementer:

- `webster.yaml` and `weaver.yaml` each gain `batch_profile`, which names a profile under `batcher.yaml`'s `profiles`.
  Webster's template names `wide`, the same grouping as before.
  Weaver's names `identity`, one card per batch, which needs no estimator.
- `batcher.yaml` keeps only the profiles.
  `batcher.Active` is replaced by `batcher.Named(dirs, profile, chooser)`, where `chooser` is the full name of the implementer key, so an unknown name is refused as `webster.batch_profile "x" names no profile under batcher.profiles`.
  `batcher.LoadProfiles` builds every profile and is now the module's config check, so a broken profile is refused even before an implementer names it.
- Weaver's ladder starts on Haiku: `haiku[medium]`, then `sonnet[medium]`, then `opus[high]`.
  A detailed plan card keeps a one-card session small, which is where Haiku is cheap.

## Retiring `batcher.active`

- Any layer that still sets `active` is refused at load with `ErrRetiredKey`, which names the file and the way forward:
  set the implementer keys, then delete the key by hand or run that layer's reconcile.
  The local layer admits the key, as before, so it reaches this refusal instead of a generic one.
  A task's run settings that set it are refused through `RetiredWayForward`.
- A hub's base `batcher.yaml` loses the key through a one-time reinterpretation, `batcher.RetireActive` (ID `batcher-active-retired`).
  It removes the key whatever it named and reports the value it held, so an operator who had picked a profile other than `wide` can carry it over to `webster.batch_profile`.
- The loom run's Preflight check now resolves both implementers' profiles, and its way forward names both keys in place of `batcher.active`.
  The Webster and Weaver rows' Stuck reasons name the implementer key that chose the profile.

## Design decisions

- The profile name reaches each shed producer through the implementer's loaded config (`RunDeps.Config.BatchProfile`).
  `batcher.yaml` is still re-read on every row call, so a profile edited after a Stuck takes effect when the row is re-stepped.
- The hub reinterpretation always removes the key and never leaves it flagged, since a key that stayed would refuse every load.
  Its report line carries the way forward for a hub that had chosen a different profile.
- The bench that measures Weaver on this setup is a separate entry and is not part of this change.

## Tests

- `internal/batcher`: `TestNamed` covers name resolution, the identity default, layer merging, the refusals, and the retired `active` key in a worktree file and in a repo default file.
  `TestLoadProfiles` covers building every profile, and `TestRetireActive` covers the hub rewrite.
- The loomshed, loomrecipe, webstercli, configsync and engine config tests now choose the profile through `batch_profile` and expect the new template values.
  The webstercli PersistentPreRunE test gains a row for a file that still sets `active`.

## Merge danger

**Door:** one-way
**Blast radius:** batcher
