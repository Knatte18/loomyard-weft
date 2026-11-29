# Finalize and batch gates take no inert-history carry from another tree

`inert-carry-exact-at-finalize` · Task · bug, gate · draft

Depends on: [`source-guards-in-batch-gate`](design-source-guards-in-batch-gate.md)

## Seen

In gate-reuse-green-tree, Code-Review round 1, finding F8, accepted as a gap.
Its entry says Finalize's post-merge gate and the batch gate reuse a pass only on the exact tree.
The inert-history carry still reuses an ancestor's pass on another tree for every gate key when `gate.inert_paths` is set.
This hub sets no `gate.inert_paths`, so it does not reach this hub.

## Idea

`carriesOverInert` returns false when the green run's call is the Finalize or batch gate:
`openGreen` passes the gate key into its green run and compares it with the named key constants `gateslot` holds.
Check first which key constant names Finalize's post-merge gate in every run kind.
