# Carry Finalize's gate over a parent move of inert files alone

When the parent branch moves while a change waits to land, the landing gate merges the new tip in and runs again.
A call of the `finalize` gate key took no carry over inert-only history,
so a parent move that changed only files `gate.inert_paths` lists, such as `*.md` or `doc/*`, reran every tier whole.
On a hub whose slow tier takes about ten minutes, each such move cost a full rerun.

A `finalize` call now carries a whole tier over an inert-only diff, as every other key does.
It takes the carry only from an ancestor entry that a run passed on the ancestor's tree (`ran_on_tree`),
never from an entry an earlier carry wrote.
So the gate that lands a change still stands on a real run, whose tree differs from its own by inert files alone.

## What changes

- `internal/gatecore`: `CarriesOverInert` no longer refuses a call that stands only on passes of its own tree,
  and `InertCarryFacts.ExactTreeOnly` is gone.
- `internal/gatecli`: `newestWholeAncestor` takes `ranOnTreeOnly`.
  `carriesOverInert` sets it for a `finalize` call, so such a call skips an ancestor entry no run passed on its tree.
  The diff-base lookup in `diffBaseGroups` passes `false`; a `finalize` call still takes no green ancestor as its diff base.
- The `gatecli` package doc and `docs/dotnet-hub.md` describe the new carry.
- `TestGreenRunSubtract_InertCarry` drives `subtract` over a real repository:
  a `finalize` call carries a pass that ran on the ancestor over a `.md` commit,
  runs over an entry an earlier carry wrote and over a source-file commit,
  and another key still carries the carry-written entry.

## Design decisions

- **The carry is the fix, not a landing-side shortcut.**
  The carry runs in the gate itself, so it covers every way the landing gate reruns after a parent move:
  a pre-verify outrun by a landing, a locked pass after a merge-in, and a run that lands alone.
- **The rest of the exact-tree rule stays.**
  On its own tree a `finalize` call still reuses only entries marked `ran_on_tree`.
  It still takes no green ancestor as its diff base.
  The guard step, a run with args and a partial invocation still carry nothing over inert history.
- **Holding the parent still while a landing gate runs needs no new mechanism.**
  The landing queue and the parent lock already keep the parent fixed while a locked Finalize pass gates.
  A sibling lands only once the lock holder lands or fails.
  The one gate that runs while the parent can move is the lock-free pre-verify.
  When a move under it changes inert files alone, the locked pass now carries that pre-verify's passes.

## Merge danger

**Door:** two-way
**Blast radius:** gate
