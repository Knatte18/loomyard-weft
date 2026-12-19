# Measure dobby CPU, process starts and memory after in-process passes

Adds the study `docs/research/dobby-pass-wave-followup-004f87.md` and its entry in the `docs/research/README.md` index, under speed.
The study measures the prime dobby on Neve on 2026-12-19, on a build holding three deployed changes:
no probe-tick pass for a run whose child is driving (`be979889c`),
batten passes inside the dobby's own process (`0dbcebed4`),
and the bounded git object cache and lower heap growth target of waiting processes (`5b909d441`).
It compares the figures with those taken on Neve on 2026-12-18.

The figures, from a 3,087-second `ps` sample and the dobby's `/proc` CPU counters while it drove 13 to 15 runs:

- **CPU.** The dobby and its waited descendants used about 62 CPU minutes per hour, against about 120 before.
  The dobby's own threads, which now run the passes, took about 24 of them.
- **Process starts.** No batten pass process started.
  The dobby's direct children fell from about 3,600 starts per hour to about 270, of which 161 are pusher processes.
- **Memory.** The dobby's resident memory had a median of 264 MiB and a maximum of 365 MiB;
  with its children, a median of 454 MiB and a maximum of 1,262 MiB, against about 1,536 MiB before for the dobby and four pass processes.
  The lower heap growth target also acts on these figures, so the fall is not due to in-process passes alone.

Design decisions:

- The load was 13 to 15 runs, the hub's load at the time, not the nine or ten the comparison names; the study states this as a limit.
- A pause cut the sample at 3,087 seconds of a planned 3,300; the per-hour figures scale the span measured.
- Process counts and the descendants' CPU are lower bounds: a process shorter than the half-second sample interval is missed, and a double fork's grandchild is not in the dobby's child CPU.

Two findings ask for a decision: whether to profile the dobby's own remaining CPU, and whether to fold the pusher's process starts into the dobby.

## Merge danger

**Door:** two-way
**Blast radius:** docs
