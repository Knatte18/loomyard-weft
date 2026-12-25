# On Septim: run a memory test, urgent after a second compiler crash

`septim-memory-test` · Note · user, farm

**Urgent since 2026-12-23 18:44: the Go toolchain on Septim has now crashed in two unrelated ways on one day.**

## What was seen

1. At 15:23 a tier2 gate run of `./internal/planglyph` stopped with a SIGSEGV in `go/types.(*Checker).assignVars` while building package `runtime`.
   The bad pointer `0x40034cf23f65150` looks like its neighbour `0x34cf23f651b0` with one extra bit, bit 58, set.
   That fits a single-bit memory error, and the same command passed on the next run.
   Log: `_bolt/.lym/gate/runs/20261223T142357Z-tier2-501722.log`.
2. From 18:44 every build of `internal/hubforge` for one tree, that of `gate-outputs-agents-guess-at`,
   stopped with `internal compiler error: panic: assertion failed`, four times in a row.
   The same vet passed on Neve, by the run's own report, and other trees passed on Septim in the same minutes.
   That fits a damaged file in the farm's Go build cache, which lies in RAM.
   Log: `_bolt/.lym/gate/runs/20261223T174458Z-tier0-3133779.log`.

Neither is proof of bad memory, but a memory error explains both.
Bad memory can also make a gate pass or fail wrongly, so the test matters for every result Septim gives.

## Since the CPU was replaced

Septim's CPU was replaced on 2026-12-25, a Ryzen 7 9800X3D with a Ryzen 9 9950X3D, so both crashes above came on the old CPU.

- The measurements of that day saw no compiler crash (`docs/research/farm-new-cpu-gate-times.md`).
- At 11:38 UTC the same day, after those measurements, a .NET runtime crashed with `System.ExecutionEngineException`
  in the tier1 run of `lym gate test --gate upkeep` on Septim. Every test of the run passed.
  Its cause was not looked into.
  Log: `_bolt/.lym/gate/runs/20261225T113851Z-tier1-3371095.log`.

## The step

On Septim: test the memory when the farm has no work, since the test restarts the machine and takes the farm down while it runs.
The restart also empties the farm's build cache.

1. Run `mdsched.exe` on Windows and choose to restart now, or boot MemTest86 from a USB stick for a more thorough test.
2. If XMP or EXPO is on in the BIOS and the test finds errors, turn it off and test again.
3. If errors remain, test one memory stick at a time to find the faulty one.
