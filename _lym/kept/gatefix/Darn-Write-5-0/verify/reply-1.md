Fixed `lymnet/farmserve` `TestScheduler/FreeSpaceShortAfterATrimAnswersBusy` (commit `fix: give the fake RAM root a size in the busy-after-trim test`).
The test was wrong: its fake root set no size, and it still expected the busy refusal without the size beside the free space.
The row now gives the root 16384 MB and expects `4000 MB free of 16384 MB after a trim`, which is stricter than before.
Product code is unchanged.

`lym gate test ./lymnet/farmserve` and `lym gate test --gate darn-write` passed.
Nothing is left unfixed.
The gate run skipped one test for a missing program on both the farm and this machine (`internal/gatecli` `TestNextestJUnitContract`: `cargo is not on PATH`), so the pass does not cover it.
