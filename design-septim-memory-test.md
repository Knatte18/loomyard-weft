# On Septim: run a memory test, programs have crashed there on both CPUs

`septim-memory-test` · Note · user, farm

**Due: programs on Septim have crashed in ways that fit a memory error, on both the old and the new CPU.**

## What was seen

1. 2026-12-23 14:23 UTC, old CPU: a tier2 gate run of `./internal/planglyph` stopped with a SIGSEGV in `go/types.(*Checker).assignVars` while building package `runtime`.
   The bad pointer `0x40034cf23f65150` looks like its neighbour `0x34cf23f651b0` with one extra bit, bit 58, set.
   That fits a single-bit memory error, and the same command passed on the next run.
   Log: `_bolt/.lym/gate/runs/20261223T142357Z-tier2-501722.log`.
2. 2026-12-23 from 17:44 UTC, old CPU: every build of `internal/hubforge` for one tree, that of `gate-outputs-agents-guess-at`,
   stopped with `internal compiler error: panic: assertion failed`, four times in a row.
   The same vet passed on Neve, by the run's own report, and other trees passed on Septim in the same minutes.
   That fits a damaged file in the farm's Go build cache, which lies in RAM.
   Log: `_bolt/.lym/gate/runs/20261223T174458Z-tier0-3133779.log`.
3. 2026-12-23 21:09 UTC, old CPU, and 2026-12-25 11:38 UTC, new CPU: a .NET runtime stopped with `System.ExecutionEngineException`.
   Every test of the second run passed all the same.
   Logs: `_bolt/.lym/gate/runs/20261223T210904Z-tier1-927593.log` and `20261225T113851Z-tier1-3371095.log` beside it.

The CPU was replaced on 2026-12-25, a Ryzen 7 9800X3D with a Ryzen 9 9950X3D, so it is not the likely cause of the third.
What stayed the same is the memory, its 6000 MT/s setting and .NET itself, and the crash reports do not tell which of them it is.
Windows has logged no hardware error (WHEA), which does not clear memory without ECC.
The gate measurements of 2026-12-25 saw no compiler crash (`docs/research/farm-new-cpu-gate-times.md`).

None of this proves bad memory.
Bad memory can also make a gate pass or fail wrongly, so the test matters for every result Septim gives.

## The step

On Septim: test the memory when the farm has no work, since the test restarts the machine and takes the farm down while it runs.
The restart also empties the farm's build cache.

1. Run `mdsched.exe` on Windows and choose to restart now, or boot MemTest86 from a USB stick for a more thorough test.
2. If XMP or EXPO is on in the BIOS and the test finds errors, turn it off and test again.
3. If errors remain, test one memory stick at a time to find the faulty one.
