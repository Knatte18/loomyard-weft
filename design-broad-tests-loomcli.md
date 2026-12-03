# loomcli: broad flow tests in place of narrow ones

`broad-tests-loomcli` · Task · enhancement, loom, testkit · running · Code-Burler-Review

## Why

`internal/fabricengine` replaced its narrow tests with a few broad flow tests and moved its rules into table rows of a pure core,
and its `tier1` package time fell from 155 s to about 6 s (`docs/research/speed/fabric-engine-redesign-2026-12.md`).
`internal/loomcli` is among the slowest packages the gate exempts from its time budget (`package_budget_exempt` in the hub's `gate.yaml`, 235 s).
This task gives it the same cut, under `PATTERN-test-speed`'s Test economy.

## What to do

- Measure the package's `tier1` time before the change: three runs of
  `lym gate test --host local --tier 1 --no-carry ./internal/loomcli -- -count=1`, median of the package time.
- Replace the package's narrow tests that start real processes, repositories or runs with a few broad flow tests
  through its exported verbs, one per family of behaviour.
- A rule whose corners need tests moves into a pure function or table, tested by rows at tier 0,
  where it does not already live in such a part.
- Keep any test that guards against data loss or corrupted state, or that pins a bug that broke before.
- Measure again the same way, after.
- Lower the package's `package_budget_exempt` row to the measured time with headroom, or remove it when the package fits the default budget,
  with `lym config gate` from the prime: say so to the parent, which makes that change.

## Report

The change description gives the before and after medians, the top-level test count before and after,
and a list of the behaviours the deleted tests pinned that neither a broad test nor a table row still reaches.

## Run cap

Six timing runs of the package: three before, three after, each `--host local`; one rerun of a run that fails for a reason outside the change.
