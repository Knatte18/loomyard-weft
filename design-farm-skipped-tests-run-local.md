# Run locally the tests a farm finalize call skipped

`farm-skipped-tests-run-local` · Task · enhancement, gate, farm · running · Code-Burler-Review

## Seen

`docs/research/finalize-webster-gate-time.md` section 1:
a finalize call on Septim skips 32 tests that Neve runs, the Landlock, subordinate id mapping and toolchain tests,
about 195 s of Neve's package time.
Nothing runs them before a landing unless the call falls back to Neve.
Septim is not always reachable, so the gate cannot rely on either machine alone.

## What to build

When a finalize call ran on a farm peer, the landing also runs on the local machine the tests that call skipped for the peer's missing capabilities,
and the landing waits on both results.
The tests are chosen by the skip reason each test gives, never by a list kept by hand.
A call that already ran on the local machine runs nothing more.

## Measure

State the added cost per landing in processes and tests run, read from `lym gate report`, never in wall seconds.
