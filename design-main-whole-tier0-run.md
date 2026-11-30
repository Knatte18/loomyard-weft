# A whole tier0 run on main beside narrowed landings

`main-whole-tier0-run` · Note · enhancement, gate, landing

Depends on: [`finalize-tier0-merged-scope`](design-finalize-tier0-merged-scope.md)

## Seen

`finalize-tier0-merged-scope` narrows `Finalize`'s tier0 to the packages the merged change reaches when the parent moved, and `d193c1ae0` narrows it on an unmoved parent.
A narrowed landing can miss a test the import graph cannot reach from the change, such as one that reads another package's files.
After both, tier0 runs whole only at an adopt gate and at a `Finalize` with an unmoved parent and no other pass.
This hub's `gate.gates` holds no upkeep key, and the template's upkeep key has scope `marked`, so it runs only `//lym:only upkeep` tests.

## Idea

Run tier0 whole on main at a bounded rate, such as with the board tidy after landings or once a day, and report a red run to the orch with the landings since the last green one.
