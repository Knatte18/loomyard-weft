# Decisions from the finalize and webster gate time study

`finalize-webste-bac171-decisions` · Note · feature

Depends on: [`finalize-webster-gate-time`](design-finalize-webster-gate-time.md)

The study `docs/research/finalize-webster-gate-time.md` landed with `finalize-webster-gate-time`.
These findings ask for a decision:

1. **Keep finalize and webster on Septim.**
   Whole-tree tier2 takes a median of 272 s on Neve (`-p=4`) and 101 s on Septim (`-p=16`).
   Every Neve run since 2026-12-15 was a fallback from an unreachable farm or a machine that approved no peer;
   on 2026-12-16 from about 08:00 to 17:00 UTC every finalize run was on Neve.
   Keeping the farm connected and its peer approved is worth about 170 s per call that now falls back.
2. **Of the two ways to cut finalize, the study recommends splitting one call across Neve and Septim.**
   Estimated saving about 15 to 25 s a call on Septim's 101 s, unmeasured, and only with both machines up.
   Running only the reached packages saved about 19 s a call on Septim on record,
   and was reverted on 2026-12-11 for missing breaks the import graph cannot see.
   Decide whether to build the split, after the placement step.
3. **Coverage gap on Septim.**
   A finalize call on Septim skips 32 tests that Neve runs (Landlock, subordinate id mapping, toolchains), about 195 s of Neve's package time.
   Nothing runs them before a landing unless the call falls back to Neve. Decide whether they need a run of their own.
4. **Neve's fallback parallelism.**
   Neve has 12 threads and runs each tier at `-p=4` and `GOMAXPROCS=4`; a higher value is unmeasured and costs agent CPU.
5. **The `tmuxkit` closure makes diff scopes whole.**
   273 of 274 tested packages import `internal/testkit/tmuxkit`, so a change to any of 13 low-level packages (`lymdirs`, `fsx`, `logger`, `lymcwd` and others) reaches the whole tree.
   110 of 698 landings since 2026-12-01 did so, and 24 of the 25 webster runs since 2026-12-14 ran 262 to 271 packages.
   Cutting that closure would narrow webster, with the reach risk of finding 2.
