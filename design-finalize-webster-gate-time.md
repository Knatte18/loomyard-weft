# Where finalize and webster gate time goes, and how to cut it

`finalize-webster-gate-time` · Task · research, gate, webster · starting · Worktree-Create

## Question

The finalize gate takes about 92 s per tier run on Neve and 106 s on Septim, and runs about 44,000 tests per call. The webster gate takes about 189 s on Neve and 75 s on Septim (`lym gate report --since 2026-12-15`). The operator finds both far too slow.

## Work

- From records already kept, find which packages and tiers take the time in finalize and webster, per host, and why webster is so much slower on Neve.
- Weigh two ways to cut finalize: run only the packages the change reaches, or split one call across Neve and Septim. Name what each costs in risk and time, and recommend one, with any further step for webster.
- Commit the report under `docs/research/`.

## Bounds

- Read only: `lym gate report`, `lym report timing`, the gate records and logs in the hub and archived runs, and the code. Run no gate, test tier or trial: this task makes no `lym gate test` call beyond what its own recipe rows run.
- One report, no code change.