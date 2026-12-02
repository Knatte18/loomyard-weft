# An older running build survives a gate config a newer build reconciled

A newer lym build can reconcile the hub's `gate.yaml` while an older build is still running on the same machine.
The older build then refused a value it did not know, such as the gate scope `own`.
That cost a whole run, with no test at fault:

- `lym gate test` re-read `gate.yaml` at every slot acquire, so a call that had already loaded the config at its start exited 1 with `cannot acquire a gate slot`, sometimes after a full tier had run.
- The refusal told the reader to fix the config with `lym config gate`, though the config was valid and only the stale process needed replacing.
- A loom halt on it counted as `producer-hard-failure`.
- Finalize read the call as a failed landing gate and handed it to the merge fixer, which spent its turns and halted the run for a human.

## What changes

**A gate call keeps the limits it loaded at its start.**
`gateslot.Pool` keeps the limits it last read, or the limits its caller passes to the new `KeepLimits`.
When a later read of `Limits` fails, the pool uses those kept limits and logs a warning.
`lym gate test` passes in the limits from the config it loaded at its start, so a reconcile during the call can no longer fail its slot wait.
A pool told nothing and never read before still fails as it did.

**A refusal on a hub a newer build reconciled is a build skew.**
`configengine.BuildStampPath` names the build stamp that the hub-wide reconcile writes (`hubreconcile` now uses it).
`configengine.RefusalOfNewerBuild` turns a config refusal into a `*configengine.NewerBuildError` when the stamp names a build whose revision differs from the running one and whose commit time is later.
Its message says the config needs no fix and gives the current binary as the way forward.
`gateslot.LoadConfig` returns this error for every load or decode refusal.
`loomcli`'s halt classification treats it like `stencilstore.NewerBoardCopyError`, so the halt note carries `build-skew`.

**A landing gate call refused on its config runs once more, then halts with no fixer.**
When `lym gate test` finds a gate config that is present but does not load, it prints a closing `gateslot.ConfigRefusalLine` on stderr.
`verifytree.Verify` reads that line as `Result.ConfigRefused`, which `Unjudged` now includes.
So every site that already stops on an unjudged result, rather than handing it to a fixer, does the same here.
The landing gate's `checkResult` runs a config-refused call once more before it judges the result, whether or not the gate has a flaky sink.
The rerun is a fresh `lym` process, so it runs the on-disk binary, which reads a config a newer build wrote.
A second refusal halts the row with `LandingStopPrefix` and charges no fixer turn.

**Reinterpretation docs.**
The "Config reinterpretation" rule in `pattern/PATTERN-config-layers.md`, the `configreg.Reinterpretation` doc and the Reinterpretations section of `internal/configreg/doc.go` now cover the case `gateslot.MoveWriterKeysToOwnScope` already implements.
A hub that tuned one key of a per-name entry, such as a gate key's tiers, holds the whole entry, which pins the template's old value of every other key without the hub having chosen it.
A reinterpretation may move such a value forward to the new template default and report each move.
The same background now also records the build-skew rule above.

## Design decisions

- The build is judged newer by revision and commit time, which is the rule `stencilstore` uses when no ordering is registered.
  The stamp is per machine and names the build that last reconciled on this machine.
  That is the case these failures hit: a binary installed on the same machine as the running process.
- The pool keeps limits only as a fallback.
  A successful read still takes effect at once, so a lowered `gate.slots` still applies to the next acquire.
- The landing rerun applies only to a config refusal.
  A runner crash, a memory pressure stop and a budget-only result still halt with no rerun, as before.
- `lym config gate` validation and a Preflight check of gate scopes are left out.
  The refused value was valid for the newer build, so validating at write time would not have caught it.
  The gate call already loads and checks its config before running any tier.

## Tests

- `TestAcquire_FailedLimitsReadFallsBackToKeptLimits` (gateslot): with nothing kept, a failed read still errors; limits kept at the start, or from the last successful read, let the acquire succeed.
- `TestRefusalOfNewerBuild` (configengine): table over a newer, the same and an older build, a missing or malformed stamp, a running build with no commit time, and no board.
- `TestStep_ProducerErrorWritesTheHaltNoteAndNoReflection` (loomcli): new row in which a wrapped `NewerBuildError` writes `anomaly: build-skew`.
- `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` (verifytree): new row for the config refusal line, which counts as unjudged.
- `TestVerifyGate_RerunsATestFailureOnce` (landingshed): a config-refused call runs once more and passes, does so with no flaky sink too, and halts on the rerun's log when it refuses again.
- `TestGateTest_Scenario` (gatecli): the config refusal scenario reads the error envelope after the closing config refusal line.
- The gateslot line-finder table gains rows for `FindConfigRefusal`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
