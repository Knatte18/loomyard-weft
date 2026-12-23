# On Septim: run a memory test

`septim-memory-test` · Note · user, farm

## What was seen

A tier2 gate run of `./internal/planglyph` on 2026-12-23 at 15:23 stopped because the Go toolchain itself crashed.
It got a SIGSEGV in `go/types.(*Checker).assignVars` while building package `runtime`, before any test ran.

The bad pointer `0x40034cf23f65150` looks like its neighbour `0x34cf23f651b0` with one extra bit, bit 58, set.
That fits a single-bit memory error.
The same command passed on the next run.

It is one crash, so it proves nothing alone:
a search of all gate logs kept in the Bolt checkout on 2026-12-23 found no other crash of this kind.

Log: `_bolt/.lym/gate/runs/20261223T142357Z-tier2-501722.log`.

## The step

Test Septim's memory when the farm has no work, since the test restarts the machine and takes the farm down while it runs:

1. Run `mdsched.exe` on Windows and choose to restart now, or boot MemTest86 from a USB stick for a more thorough test.
2. If XMP or EXPO is on in the BIOS and the test finds errors, turn it off and test again.
3. If errors remain, test one memory stick at a time to find the faulty one.

## Until then

A second crash of this kind on Septim makes the test urgent.
