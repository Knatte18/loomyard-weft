# Correct doc claims that recent code changes made wrong

Three claims in the docs no longer matched the code after the changes landed since `c2fcc0054`.
Only text is changed.

## Corrected claims

- **Records of a run** (`docs/hub-view.md`).
  The list of records the hub view shows for a run left out the dossier.
  `readRecords` in `internal/viewcli/records.go` lists it after the change description.
- **Verify fixer** (`contracts/specs/loom-plan-spec.md`).
  The spec said that Weaver sends every failure that survives a rerun to a cold verify fixer.
  A failure no source edit can fix, such as a shell that cannot start, now stops the row with no fixer:
  `unfixableCause` in `internal/weaverengine/failedstep.go` decides it.
- **What starts the hub's config reconcile** (`docs/shared-libs/configengine.md` and the package tree in `docs/overview.md`).
  Both named only the start verbs and verbs outside `lym config`.
  A `--set` or `--unset` of a `beam.autonomy_cells` entry also starts it
  while the hub's `beam.yaml` uses the earlier names of the autonomy levels:
  `ReconcileCellNames` in `internal/hubgeom/hubgeom.go`.

## Scope of the check

The check covered `README.md`, `contracts/specs/` and `docs/` without `docs/research/` and `docs/benchmarks/`,
and only claims about code changed since `c2fcc0054`.
Other claims in these files were not checked again.

## Merge danger

**Door:** two-way
**Blast radius:** docs
