# Broad flow tests for the packages exempt from the test time budget

`broad-tests-slow-packages` · Note · enhancement, testkit, gate, loom, reed, fabric, reconcile, farm

## Seen (2026-12-03)

`internal/fabricengine` replaced its 466 narrow tests with 24 broad flow tests (`42172d7c2`),
with its rules moved to table rows in `internal/fabriccore` at tier 0.
Its `tier1` package time fell from 155.3 s to a median of about 6 s on neve,
measured in `docs/research/speed/fabric-engine-redesign-2026-12.md`.
This applies `PATTERN-test-speed`'s Test economy and `PATTERN-fabric-core`'s rule split,
and scribe's testing skill already asks for it (expensive tests drive broad flows; a rule's corners move into cheap code).

The packages the gate exempts from its time budget, in the hub's `gate.yaml` `package_budget_exempt`,
have not had the same cut: `internal/gatecli`, `internal/loomcli`, `internal/reedengine`, `internal/reedcli`,
`internal/fabriccli`, `internal/pairteardown`, `internal/hubreconcile` and `internal/farmlisten`.

## Idea

Each of those packages gets the same cut, one package per task, so each run is measured alone:
its narrow tests over real processes or repositories are replaced by a few broad flow tests through its exported API,
and a rule that needs corners tested moves into a pure part tested by table rows at tier 0.
The run measures the package's `tier1` time before and after, with `--host local`,
and lowers or removes the package's `package_budget_exempt` row.
The deleted tests' file list is skimmed for a behavior that has neither a broad test nor a table row and that is wanted kept.
