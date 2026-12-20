# Farm machine septim runs short of free space during gate runs

`farm-short-of-space-mid-run` · Note · bug, farm, gate

Imported from [issue #529](https://github.com/Knatte18/loomyard/issues/529).

**What happened.** During a code-review fix round, two `lym gate test --guards` calls got `the farm ran short of free space during the run` for tier0 on the farm machine `septim`, and reran it on the hub.
From the note: "which added minutes of slot waits".

**Why it is abnormal.** A farm machine that cannot finish a run for lack of space costs a second run and a wait for a hub slot.

**What to do.** Check a farm machine's free space before placing a run on it, and reclaim or skip a machine that is short.

Provenance: farm-refuses-during-deploy-gap/burler-code-r1.md
