# Narrow the landing gate on an unmoved parent; measure the slot count

Darn runs got slower mostly in their test gates (`docs/research/darn-slowdown-study.md`).
This change cuts one of those gates and measures the setting behind another.

## Finalize gates the diff when nothing moved

Finalize ran its gate key over the whole tree on every landing.
That happened even when the writer row's verify gate had already passed the same tree over the change's impact set.
Now, when Finalize's merge-in under the lock finds the task already holding the parent's tip,
and the verified-tree record holds a pass of that exact tree by another gate call,
the landing gate runs its key over the diff from the merge base instead.
The parent's tip passed the landing gate when it landed, so only the packages the change reaches need running.
The finalize key reuses only passes of the exact tree, so the earlier verify passes carry,
and the gate runs only the tiers or packages they did not cover.
Every other case gates the whole tree as before:
a merge that brought parent commits, a tree only Finalize's own calls passed, the tree after a fixer's commits,
a batch of several runs, and a record or HEAD that cannot be read.

- `lym gate test --diff` runs a `--gate` key of scope `all` over the computed scope.
  It is refused without `--gate` and beside a key of another scope, each refusal naming its way forward.
  `gateslot.DiffFlag` and `gateslot.DiffCall` render it.
- `verifytree.PassesOnTree` names the commands whose pass the verified-tree record holds for a tree.
- `landingshed`'s verify gate gains `overDiff` and a `treePasses` seam, and Finalize records whether its last merge-in was up to date.
- The package docs of `gatecli`, `landingshed` and `verifytree` state the new behavior and its bound.

## The gate slot count

`docs/research/speed/gate-slot-count-2026-11-30/` reads the hub's gate run records to find the slot count.
It holds the report and the scripts behind it.

| Slots | Tier1 runs | Mean wait, s | Median wall, s | Median wait and wall, s |
| --- | --- | --- | --- | --- |
| 4 | 80 | 12 | 336 | 341 |
| 2 | 118 | 49 | 165 | 172 |
| 3 | 142 | 12 | 239 | 242 |

Mean slot wait over every tier run was 53 s with 2 slots and 59 s with 3.
Two tier1 runs side by side complete as many runs per hour as three, and four complete fewer.
The report names 2 slots, down from the hub's 3, with its limits:
the periods also differ in `GOMAXPROCS` and machine load, and the 2-slot period is 20 hours.

## Design decisions

- Narrowing needs both an up-to-date merge-in and another call's pass of the same tree.
  Together they mean the parent did not move since that verify ran, so the diff from the merge base is the change under test.
- Finalize's own whole and narrowed calls do not count as another call's pass, so a fixer's commits land only behind a whole gate.
- A failure to read the record or HEAD logs and gates the whole tree, since the narrowing only saves time.
- The hub's `gate.slots` value is a hub config write, so this change leaves it as it stands; the report names the value to set.
- The slot count comes from the existing records alone, with no new trial runs.

## Tests

- `TestFinalize_GateAndFixer` gains a table: an unmoved parent with another call's pass gates `<call> --diff`.
  Only the key's own passes, a merge that brought parent commits, and an unreadable record each gate the whole call.
- `TestGateTest_Scopes` runs `--gate finalize --diff` over a hub and checks the computed scope from the merge base and its guard step.
  It also checks the refusal beside a key of scope `diff`.
- `TestGateTest_RefusesBeforeResolvingTheHub` covers `--diff` with no `--gate`.
- `TestVerify_PerCommandRecord` checks `PassesOnTree` against the record's entries and an old-format record.

## Merge danger

**Door:** two-way
**Blast radius:** landing
