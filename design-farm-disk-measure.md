# Measure farm gates on disk against RAM

`farm-disk-measure` · Note · research, farm, gate

Depends on: [`farm-disk-storage`](design-farm-disk-storage.md)

How much time does a gate on the farm take with its files on disk, against RAM, and how many whole gates fit at once?

It starts once `farm-disk-storage` has landed and the operator has deployed it to Neve and Septim.
The orch promotes it then, and not before: the board cannot show a deploy.

Compare `gate.farm.storage` `disk` and `ram` in this hub, on one commit, with the method of `docs/research/farm-new-cpu-gate-times.md`:

- one whole `tier2` alone, cold and warm, on each;
- three at once on each, then four on disk;
- one C# gate of the sandbox hub `cs`, cold and warm, on each.

The writer asks the parent before each round whether Septim is free, and for the peak memory, since runs do not log in to Septim.
Report wall time, failed tests by name, peak memory, and whether the disk is what holds a run back.
The distribution lies on Septim's Gen 4 disk F:; a move to the faster C: is worth proposing only if it is.
