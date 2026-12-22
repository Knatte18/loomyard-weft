# Gate fixer reply

Fixed, each in its own `fix:` commit:

- `TestNoDeniedRecovery_ScannedSurfaceHasNone`: `autonomy-answerer.md` named `lym peer approve`, a denied command, as its example of an operator-only step.
  The example now reads "a peer approval".
- `TestWindowVerbs_TmuxCalls/Geometry` (`OneOptionFailureDoesNotStopTheRest/Pair`, `PrimeMark`, `FailedHookPinIsNonFatal`):
  the expected set-option counts still included the removed tenting click unset.
  They are now 17, 18 and 17, and the commit carries a `Loosened-Check` line.

Left: none of the listed failures.

`lym gate test --gate darn-write` passed tier1 and tier5 with no failed test.
Tier1 skipped tests for programs or host capabilities this machine lacks, such as cargo.

The gate also reported tests the change edits that it does not run.
I did not run them:

- tier0 in `cmd/lym`: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, `TestSpawnObservability_ProductionSpawnsAreLogged`
- tier2 in `internal/reedengine`: `TestStrandLifecycleSerial_RealTmux`, `TestStrandLifecycle_RealTmux`
