# Finalize's gate key takes no inert-history carry

A gate call reuses a tier's earlier pass through the per-worktree green record (`internal/gatecli/green.go`).
Reuse needs the same tree, with one exception:
under `gate.inert_paths`, an ancestor's whole pass carries over an inert-only diff.
That exception applied to every gate key, so Finalize's gate could land a tree no test run had seen.
The same holds for the landing queue's gate over a batch's chain commit,
which runs under the leader's Finalize gate key.
Finalize's gate and that batch gate now reuse a pass only on the exact tree.

## What changes

- `gateslot.FinalizeGateKey` names the `finalize` key once, and `goReadGates` uses it.
- `openGreen` marks the green run of a `--gate finalize` call as exact-tree only,
  and `carriesOverInert` then carries nothing.
  A pass of the exact tree still carries, so a repeated Finalize gate on an unchanged tree runs no tier.
- The `# Inert paths` section of the `gatecli` package doc states the rule and its bound.

## Design decisions

- The rule keys on the gate key. No recipe's Finalize row sets `gate_key`,
  so Finalize's gate runs `finalize` in every run kind: darn, jacquard, sampler, hardener and pawl.
  A Finalize row that names another key takes that key's carry; the package doc names this bound.
- `gate.gates.finalize.reuse: false` was no substitute, since it stops the exact-tree reuse too.
- The test of held tests in an inert carry moves from `--gate finalize` to `--gate parent-align`,
  a key that still takes the carry, with the same assertions.

## Tests

`TestGateTest_Scopes` gains a row:
after a whole pass, an inert-only commit makes a `--gate finalize` call run `./...`,
and a second call on the same tree is carried.
Before the fix the first call was carried from the ancestor's pass.

## Merge danger

**Door:** two-way
**Blast radius:** gate
