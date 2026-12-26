# Correct doc claims that recent code changes made wrong

The docs had fallen behind the code in a few places.
This change corrects these claims and touches no code:

- `contracts/specs/loom-plan-spec.md`: the per-plan verify does not always send a surviving failure to a verify fixer.
  It starts none when no source edit can fix the failure or when only budget findings stand.
- `docs/hub-view.md`: a run's records in the hub view include the dossier.
- `docs/overview.md`, `internal/dobbyengine/` row: a dobby hands its triage, intake and tidy lines to the autonomy module
  when auto is on, not at a level named `full`.
- `docs/overview.md`, `internal/hubreconcile/` row, and `docs/shared-libs/configengine.md`:
  a `lym config` `--set` or `--unset` of an autonomy cell can also start the hub config walk.
  `docs/shared-libs/configengine.md` states the condition:
  the hub's `beam.yaml` still uses the earlier names of the autonomy levels.

To check by hand: the autonomy level name in the `internal/dobbyengine/` row of the package tree in `docs/overview.md`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
