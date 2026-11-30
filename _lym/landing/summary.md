# Narrow Finalize's gate on an unmoved parent, and measure gate slots

`docs/research/darn-slowdown-study.md` found that the median landed darn run rose from 29 to 64 minutes,
mostly through gate time.
This change addresses two of its causes: Finalize's full test run, and the choice of gate slot count.

## Finalize's gate over the diff

Finalize now runs its gate key's call with a new `lym gate test --diff` flag when all of these hold:

- its merge-in under the parent lock brought no parent commits;
- the gate key has scope `all`;
- the verified-tree record holds another command's pass of the merged tree.

The tests then run over the diff from the merge base with the parent branch, not the whole tree.
A tree-scoped darn Finalize is an exception: its call already names the touched trees' targets,
which replace the scope, so `--diff` changes nothing there.
In every other case the call is unchanged, including when the gate config or the record cannot be read.
`--diff` is refused without `--gate`, and with a key of another scope.

Design points:

- Not every recorded pass counts.
  The key's own call, whole or narrowed, a call with `--` arguments or `--card` ids, and a red-first call are ignored.
- After a failed narrowed gate, a fixer's commit changes the tree, which no other command has passed,
  so the next gate runs whole.
- `TestCrossCompileLinux` is now marked `//lym:guard`, so a narrowed landing still reaches it through the guard step,
  which runs it when the change touches a file it watches.

Two bounds are accepted:

- a narrowed landing can miss a test the import graph cannot reach from the change,
  such as a test that reads another package's files,
  unless it is a `//lym:guard` test or sits in a `carry: false` tier
  (the `internal/landingshed` package doc states this bound without those exceptions);
- it trusts the parent's tip as it stands, including a tip made by an earlier narrowed landing
  or by a commit outside Finalize.

No timing of a narrowed landing was measured.

## Gate slot count

`docs/research/speed/gate-slot-count-2026-11-30/report.md` reads the gate run records and ships its scripts.
It recommends `gate.slots: 2` for this hub, which stood at 3 when measured.
A tier1 run of `darn-write` or `finalize` took this long at the median, slot wait included:

| Slots | Median wait and run |
| --- | --- |
| 2 | 172 s |
| 3 | 242 s |
| 4 | 341 s |

The recommendation has a cost: the mean wait of those runs was 49 s with 2 slots against 12 s with 3.
The periods compared also differ in `GOMAXPROCS` per tier and in machine load, and no controlled trial was run.

## To check by hand

- Set the hub's `gate.slots` to 2 if you accept the report.
  This diff does not change the setting.
- After some landings, check how often Finalize logs that its gate runs over the diff, and what that does to its run time.

## Merge danger

**Door:** two-way
**Blast radius:** landing
