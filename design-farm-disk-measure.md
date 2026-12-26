# Measure farm gates on disk against RAM

`farm-disk-measure` · Note · research, farm, gate

How much time does a gate on the farm take with its files on disk, against RAM, and how many whole gates fit at once?

`farm-disk-storage` has landed. The measurement starts once the operator has deployed it to Neve and Septim.
The orch promotes it then, and not before: the board cannot show a deploy.

Compare `gate.farm.storage` `disk` and `ram` in this hub, on one commit, with the method of `docs/research/farm-new-cpu-gate-times.md`:

- one whole `tier2` alone, cold and warm, on each;
- three at once on each, then four on disk;
- one C# gate of the sandbox hub `cs`, cold and warm, on each.

The thread count set in the farm window, and gaming mode, limit the CPUs a gate gets:
every round runs at the same count with no listed game running, and the report names the count.

The writer asks the parent before each round whether Septim is free, and for the peak memory, since runs do not log in to Septim.
Report wall time, failed tests by name, peak memory, and whether the disk is what holds a run back.
The distribution lies on Septim's Gen 4 disk F:; a move to the faster C: is worth proposing only if it is.

## Decide from the figures

`septim-six-gates` measured with all files in RAM, and `docs/research/farm-new-cpu-gate-times.md` holds its figures:
three whole gates fit at once, and four with a fifth run beside them, or six, filled the 16,384 MB RAM root.
The disk default changes what a gate keeps in memory, so these questions are settled from the new figures, not the old:

- How many whole gates may run at once on Septim, and whether a limit on whole gates alone should keep the other slots for short runs.
- Whether more than three are worth it: three already keep the CPU at 95 % or more for about 80 of their 122 s.
- What the farm should reserve per run: it counts 2,048 MB for programs, and a whole gate took 3,000 to 3,600.
  It keeps 1,024 MB of the RAM root free per run, and a gate added 1,800 to 2,100.
  It weighs the free space only as it lets a run in, so gates that arrive together all get in.

The report ends with a recommendation on each.
