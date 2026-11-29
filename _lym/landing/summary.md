# gatecli: Finalize reuses a test pass only of the exact tree it lands

With `gate.inert_paths` set, a test run could carry an ancestor's pass over a diff that changed only inert files,
and this applied to every gate key.
The gate that lands a change, or a landing batch's chain commit, could therefore skip a tier
on the strength of a pass of another tree.
A `--gate` call of `finalize` (now `gateslot.FinalizeGateKey`) no longer does that.
Other keys carry as before.

For a `finalize` call:

- `carriesOverInert` carries nothing.
- The green record is reused only for entries that a run on the current tree passed.
- `diffBaseGroups` takes no green ancestor as the diff base, so a `finalize` key of scope `diff`
  diffs from the merge base with the parent branch.

## Design decisions

- **A positive mark in the green record.**
  A carry under another key, such as Parent-Align's, writes a whole entry for the current tree
  although no run passed on it.
  Refusing the carry in `carriesOverInert` alone would let a later `finalize` call reuse that entry.
  `greenEntry` therefore gains `RanOnTree` (`ran_on_tree`), set only by `recordPass`.
  Marking the passes that ran, rather than the carried ones, means entries written before this change do not count
  for `finalize` either; it runs those tiers again.
- **Package passes beside a carried whole entry.**
  `with` normally drops a package entry that a same-key whole entry covers.
  It now keeps one that ran on the tree when no run on the tree passed the whole entry,
  so a narrowed `finalize` pass is not lost.
- **The mark and the diff base do not depend on `gate.inert_paths`.**
  A hub that sets no inert paths also gets both rules.
- **`gate.gates.finalize.reuse: false` is not a substitute:** it also stops reuse of an exact-tree pass.

Bounds:

- The rule follows the key name.
  A Finalize row whose `gate_key` names another key takes that key's carry.
- A diff from the parent merge base that changed only inert files still runs no tier.
  No earlier pass is involved.

`docs/dotnet-hub.md` and the `internal/gatecli` package doc state the new behaviour.
The test of held tests carried over inert history now calls `parent-align`, since `finalize` no longer carries.

## To check by hand

- A `finalize` key of scope `diff` taking its diff base from a green ancestor,
  in `diffBaseGroups` (`internal/gatecli/scope.go`):
  an inert-only diff from that ancestor would run no tier.
  The diff withholds that base from a `finalize` call;
  confirm that this closes the path.

## Merge danger

**Door:** two-way
**Blast radius:** gate
