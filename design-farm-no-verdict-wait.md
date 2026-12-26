# Run halts blocked for a human when the farm can give no verdict

`farm-no-verdict-wait` · Note · bug, gate, farm, loom

Imported from [issue #555](https://github.com/Knatte18/loomyard/issues/555).

Two runs halted `blocked` with anomaly `escalation-to-human` because the farm gave no verdict: one at `Darn-Write`, one at `Code-Burler-Fix`.
No test judged the code in either.

From the `Darn-Write` halt:

```
gate test: the call's host is farm, and no listed peer can take tier1: the peer <peer>: no farm is connected to the farm listener
lym gate test: farm fault: tier1 (not run); the farm gave no verdict for the farm's own state, and no failed run judged the code
```

From the `Code-Burler-Fix` halt:

> The verify command's run got no verdict from the farm, for the farm's own state, so no test judged the code: gate test got no verdict from the farm: tier1 (not run). No change to the code mends it, so the run stops here

This is abnormal because a farm that cannot take runs is an infrastructure state that needs no judgment about the task, yet the run stops for a human.
The way forward is to wait until `lym gate status` shows that the farm takes runs, and then resume.

What to do:

- Find why no farm was connected to the farm listener. The `Code-Burler-Fix` note does not name its cause.
- Let the driver wait on the farm's state and re-run the gate by itself, within a bound, before it escalates.

Provenance: farm-explicit-start/loom-halt.md, farm-pair-watch-limit-decisions/loom-halt.md
