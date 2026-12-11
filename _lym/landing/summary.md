# Run the repository-wide guards after Darn-Write's verify, fixer-only

The repository-wide guard tests in `cmd/lym` carry `//lym:only parent-align finalize`, and the `darn-write` and `code-burler-fix` keys run scope `own`.
So in a darn run those guards, and the `cmd/lym` and `internal/pattern` checks such as `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck`, first ran at Finalize unless the diff changed their package.
A failure there cost a landing fixer session, a fix review and a second whole-tree call.
This change runs them right after the writer is done, and hands a failure to the cold gate fixer, never to the writer.
Finalize still runs every tier on the whole tree; nothing is narrowed.

## What changes

- **Guard pass in the row-gate wrap** (`internal/gatefixer`).
  `RowFixer` gains `Guards` and `GuardsNote`.
  Each time the entry that carries the fixer passes, the wrap runs `Guards`.
  A plain failure spawns a fixer from the entry's existing budget (attempts plus one per visit), with `GuardsNote` ahead of the findings in its report.
  The entry is then judged again over the fixer's tree, and the guards again once it passes.
  If the guards still fail with the budget spent, the entry's pass stands and the failure is logged, so Finalize catches it.
  The same holds for a terminal or pending guard result, a guard error, and a fixer that cannot start.
  A failure of the entry's own gate over a guard fixer's tree goes back like any judged-again failure.
  The forked and final closures run no guards.
- **`guards` element key** (`internal/shedrecipe`).
  The gate element that carries `fixer` may also carry `guards: <gate key>`.
  `applyGateFixer` builds the guard pass as the round form of `loomshed.NewVerifyGate` over the key's call, labelled `<row> guards gate`.
  The call comes from the new `Env.GuardCommand` seam.
  When that seam answers `""`, the hub declares no such key and no guard pass runs.
  `guards` without `fixer`, or a `guards` value that is not a non-empty string, is refused with a way forward.
  A row whose fixer setting is empty runs no guard pass, since nothing would take its failure.
- **Wiring** (`internal/loomcli`).
  `guardCallSource` answers a declared key's `lym gate test --wait --gate <key>` call, and `""` for an undeclared key or a hub with no gate config.
  `gateFixerSeam` passes the guard pass on and renders a note naming the key's agent call.
  The note tells the fixer that the darn body's own gate call does not run the guard tests.
- **Darn recipe.** Darn-Write's verify element now reads `guards: darn-guards`.
- **Markers.** Every `cmd/lym` test marked `//lym:only parent-align finalize` now reads `//lym:only darn-guards parent-align finalize`.
  `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` take the same marker.
  They now run with the other repository-wide guards: under `darn-guards`, `parent-align` and `finalize`.
- **Docs.** The gate template's comment describes the optional `darn-guards` key, and the `gatefixer` and `shedrecipe` package docs describe the guard pass.

## Design decisions

- The key is `darn-guards`, of scope `marked`, so which tests run comes from the markers in the repository and not from Go code.
- The key is opt-in: it is left out of `internal/gateslot/template.yaml`.
  A marked key with no marked test refuses its call, so shipping it would break every other Go hub.
  This hub declares `gates.darn-guards: {tiers: [0], scope: marked}` in its own gate config.
  That declaration has to exist before these markers land, because a marker that names a key the config lacks refuses every `--gate` call.
- A guard failure never re-prompts the writer: the fixer gets it, and whatever the fixer leaves goes to Finalize, which still runs the whole tree.
- The guard fixer shares the verify fixer's budget and records, so a visit spawns at most attempts plus one fixers between the two.

## Tests

- `TestWrapRowGate/AGuardPassFailureGoesToAFixerAndNeverToTheWriter` covers these cases: guards pass; the fixer clears them; the budget is spent; a terminal result; an error; a fixer that cannot start; the entry failing over the fixer's tree; and a failing entry that runs no guards.
- `TestGateFixerElement` gains rows for a declared and an undeclared guards key, a non-string value, and `guards` without `fixer`.

## Merge danger

**Door:** two-way
**Blast radius:** darn
