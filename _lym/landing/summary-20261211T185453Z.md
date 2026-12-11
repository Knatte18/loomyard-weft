# Drop the stub Friction-Reflect row: Finalize ends every loom run

The `Friction-Reflect` row was a stub that returned Done at once and spawned no agent.
It stayed after `Finalize` in every loom recipe only so that a status naming it could still resume to the run's end.
No run's status on this machine names `Friction-Reflect` now, so the row goes and `Finalize` ends the run.

## What changes

- `contracts/recipes/`: the arras, tapestry, darn, hardener and sampler recipes declare `Finalize` as their sole terminal.
  `Finalize` carries an empty `on_done`, and the `Friction-Reflect` row and its header comments are gone.
- `internal/loomshed`: `NameFrictionReflect`, `NewFrictionReflect` (with `frictionreflect.go` and its test) and the row's `InterruptPolicies` entry are deleted.
- `internal/shedrecipe`: the `FrictionReflect` registry row and `frictionReflectEntry` are deleted, along with their rows in the registry, conformance and simple-entry tests.
- `internal/reportengine`: the timing-span maps no longer name a loom constant for the row.
  A local `legacyFrictionReflectRow` constant maps the old name to publish-finalize instead (see below).
- `internal/loomrecipe` tests: `frictionreflect_test.go` is deleted.
  The shape, darn, sampler, hardener, arras-alone, progress, entry-number and closed-scope tests now expect `Finalize` as the last row, with an empty `on_done`.
- `internal/loomcli`: the command's long help, the package doc, the checklist test and the commit-status test drop the row.
- `docs/overview.md` and `docs/loomyard-overview.svg` no longer mention the row.

## Design decisions

- Every hub on the owner machine was checked for a run that stands at `Friction-Reflect`, or at `Finalize` with it next.
  None stands at `Friction-Reflect`.
  The only `Finalize` runs in flight run on the installed binary, which takes them through the stub to their end.
  Under the new recipes, a run that stands at `Finalize` resumes and ends there.
  A status that is done at `Finalize` short-circuits as it did before the row existed.
- The timing report reads the history of runs that have already landed, and every one of those ends with a `Friction-Reflect` entry.
  If the name were dropped from its phase tables, each such run would count its last stretch under `other` and report a "names no phase" finding.
  The report therefore keeps the name as `legacyFrictionReflectRow`, the same way `legacyImplementerRow` keeps the implementer row's old name.
  This departs from dropping the row from the timing-span maps outright.
  The loom constant is gone; only the report's reading of old histories keeps the string.

## Merge danger

**Door:** two-way
**Blast radius:** loom
