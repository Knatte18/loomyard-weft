# Run the repository-wide guards after Darn-Write, fixed by a gate fixer

The whole-repository guards of `cmd/lym` and `internal/pattern` carry `//lym:only parent-align finalize`,
and the `darn-write` and `code-burler-fix` keys run scope `own`.
Neither package runs before Finalize unless the diff changes it, so a guard failure first surfaces at landing.
In the week of 2026-12-05 to 2026-12-11, 79 of 334 landed darn runs had Finalize tier 2 failures only in these two packages.
The most frequent were `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (67 runs),
`TestCLIForm_EveryCommand` (21) and `TestOverview_RealFilePassesCheck` (15).
Each cost a landing fixer session and a second whole-tree call, about 9.5 minutes (source: `docs/research/run-time-savings-study.md`).

This change adds a guard pass to Darn-Write.
Each time the row's verify gate passes, the pass runs a further gate key's call, whatever the diff.
A failure goes to the row's cold gate fixer, never back to the writer, drawing on the fixer's existing attempt budget.
Finalize still runs every tier on the whole tree; the change adds an earlier pass.
It narrows one thing: two tests gain a marker that makes the `upkeep` key skip them (see Design decisions).

**The pass is off in this repository until its `gate.yaml` declares `darn-guards`.**
The template leaves the key out, and the diff touches no `gate.yaml`, so merging this change alone saves no time.

## What changes

- `contracts/recipes/darn-recipe.yaml`: the verify gate element gains `guards: darn-guards`, beside its `fixer` key.
- `internal/shedrecipe`: a gate element may carry `guards`, the gate key of the row's guard pass.
  - `splitGateFixer` refuses `guards` on an element without `fixer`, and a value that is not a non-empty string.
  - `applyGateFixer` builds the pass through the new `resolveGuardsGate`, the round form of `loomshed.NewVerifyGate` over the key's call.
    It is held by `Env.VerifyHold` and labelled `<row> guards gate`.
  - New `Env.GuardCommand` reads the key's call.
- `internal/loomcli`: `guardCallSource` implements `GuardCommand`.
  It answers `""` for a key the hub's `gate.yaml` does not declare, which turns the pass off.
  `gateFixerSeam` also renders the guard call into a note that opens the guard fixer's report (`guardsNoteFormat`).
- `internal/gatefixer`: `RowFixer` gains `Guards` and `GuardsNote`, and `WrapRowGate` wraps the entry's gate in `guarded`.
  - A failure of the pass spawns a fixer with the same spawn path as an entry failure (`spawnFixer`, split out of `spawnAndJudgeAgain`).
    The entry's own gate is then judged over the fixer's tree, and the pass runs again once it passes.
  - Any other outcome leaves the entry passed and is logged when the pass did not pass:
    a pending or terminal result, an error reading the call, a spent budget, or a fixer that cannot be started.
    Finalize then catches whatever remains.
  - One call spawns at most attempts plus one guard fixers.
  - The forked and final closures run no pass.
- Test markers: the whole-repository guards of `cmd/lym` and the tree-sitter link check and Linux cross-compile name `darn-guards parent-align finalize`.
  `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` carried no marker before and ran under every key's call.
  Each now carries a `//lym:only` marker naming every gate key but `upkeep`, `darn-guards` among them,
  so a call under `upkeep`, or under a key a hub adds outside that list, skips them.
- Docs: `pattern/PATTERN-gate-slot.md` lists the pass as a site, and `pattern/PATTERN-test-speed.md` gains the `darn-guards` row and marker rule.
  The `internal/gateslot/template.yaml` comment, `internal/gatefixer/doc.go` and `internal/shedrecipe/doc.go` describe the key.

## Design decisions

- **Opt-in by key.**
  The template leaves `darn-guards` out, since a gate key's scope is a hub's own.
  A hub must declare it in `gate.yaml`, as scope `marked`, which runs only the tests marked for it.
  A hub without the key, and a row whose fixer is off, run no pass, so this repository's own `gate.yaml` is not touched by the diff.
- **A guard failure never reaches the writer.**
  The pass reuses the verify gate's cold fixer and its budget instead of adding a fixer type.
- **A failure the fixer leaves is not a failure of the row.**
  The entry's pass stands and Finalize decides, as it did before this change.
- **Marker names.**
  Naming `darn-guards` on the guards, instead of widening the `darn-write` key to scope `all`,
  keeps every other `own` call as narrow as it was.

## Check by hand

- No claim of time saved is measured here: the pass costs about 9 s a call by the study's figure, and no before and after run was taken.
- Nothing was run against a live hub with `darn-guards` declared.
  Declare the key, run a darn task whose diff leaves the two packages unchanged, and confirm that the pass runs after the verify gate and that a guard failure goes to the fixer and not the writer.
- The guard fixer's note (`guardsNoteFormat` in `internal/loomcli/gatefixer.go`) tells the fixer to run the guard call and then the row's own gate call.
  Check that a guard fixer does run the row's own call, since the note is its only prompt to.
- Check that the guard pass appears at every list of gate-call sites in `pattern/PATTERN-gate-slot.md`, not only the one this change adds to.
- Check that the two new markers narrow nothing that matters.
  The `cmd/lym` guards that already named `parent-align finalize` only gain `darn-guards`, so they lose no call.
  The two unmarked tests lose the `upkeep` call and any hub-added key outside their list;
  confirm no such key relies on them.

## Merge danger

**Door:** two-way
**Blast radius:** gate
