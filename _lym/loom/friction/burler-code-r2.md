# Burler code fix, round 2: the gate had no farm

`lym gate test` mostly refused with `no listed peer can take tier0` (peer `septim`, no farm connected), over several calls across about ten minutes.
Some calls ran the target tests locally and then refused at the guard step, so `--guards` never went green, tier1 never ran and no new assertion was red-checked.
The fixer-report's deferred section names what is still owed.
