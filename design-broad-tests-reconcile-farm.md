# hubreconcile and farmlisten: broad flow tests in place of narrow ones

`broad-tests-reconcile-farm` · Task · enhancement, testkit, reconcile, farm

Depends on: [`broad-tests-gatecli`](design-broad-tests-gatecli.md), [`broad-tests-loomcli`](design-broad-tests-loomcli.md), [`farm-language-seam`](design-farm-language-seam.md)

Darn bundle (operator, 2026-12-03: mix everything together for fewer runs).
The cut below applies to `internal/hubreconcile` and `internal/farmlisten`, one after the other.

# Part: broad-tests-hubreconcile

### Seen (2026-12-03)

`internal/fabricengine` replaced its 466 narrow tests with 24 broad flow tests (`42172d7c2`),
with its rules moved to table rows in `internal/fabriccore` at tier 0.
Its `tier1` package time fell from 155.3 s to a median of about 6 s on neve,
measured in `docs/research/speed/fabric-engine-redesign-2026-12.md`.
The package in this task's title is exempt from the gate's time budget in the hub's `gate.yaml` `package_budget_exempt`.

### Wanted

The package in this task's title gets the same cut, shaped like `broad-tests-gatecli` and `broad-tests-loomcli`,
following scribe:testing's Coverage rules, `PATTERN-test-speed`'s Test economy and `PATTERN-fabric-core`'s rule split:

- narrow tests over real processes or repositories become a few broad flow tests through the exported API;
- a rule that needs its corners tested moves into a pure part tested by table rows at tier 0;
- the package's `tier1` time is measured with `--host local`, three runs before and three after, with at most one rerun;
- the package's `package_budget_exempt` row is lowered or removed, reported to the orch, which edits it from the prime.
