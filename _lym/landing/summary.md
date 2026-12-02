# Gate survives a newer build's config; reinterpretation may move a pin

A newer lym build can reconcile a hub's `gate.yaml` while an older build's `lym gate test` is still running.
The older build then re-read the file for a gate slot, rejected a value it did not know (scope `own`), and exited 1 with no test failed.
Finalize counted that as a failed landing gate; the fixer had no turn left, so the run halted for a human.
The same refusal halted Darn-Write and Code-Burler-Fix runs, and a repeated `gate test` run passed on the second try.

The config was valid for the newer build.
The stale process was what needed replacing, and the old way forward ("fix it with `lym config gate`") pointed at the wrong thing.

Closes #362
Closes #364
Closes #365
Closes #366

## What changes

- **Build-skew class for a config refusal.**
  `hubreconcile` now writes `config-writer.json` into the hub-wide config's scratch dir once its hub-wide commit lands, naming the running build.
  A build older than the one the file names never overwrites it.
  `configengine.RefusalOfNewerBuild` wraps a config refusal as `*configengine.NewerBuildError` when that file names a build newer than the running one.
  Its message names both builds and the way forward: run the step again on the current lym binary.
  `gateslot.LoadConfig` applies it to every refusal, so no caller needs to.
- **Halts and anomalies.**
  `loomcli`'s halt note treats a `NewerBuildError` in the chain like the existing newer-stencil skew:
  the halt is classed `build-skew` and no producer is held at fault.
  The `loomengine` anomaly docs now say the class covers a config refusal.
- **A running `gate test` keeps its limits.**
  `gatecli` hands the gate limits it loaded at its start to the slot pool (`Pool.KeepLimits`).
  A later read of the config that fails during a slot wait falls back to the kept limits, or to the last read that succeeded, with one warning per run of failed reads.
  A limits count below 1 still refuses in the slot wait.
  The load at the start of the call still refuses on an absent or bad config.
- **A refusal is reported before any tier runs, and marked in the log.**
  `gate test` prints a config refusal line (`gateslot.ConfigRefusalLine`) on stderr when its gate config does not load.
  `verifytree.Result` gains `ConfigRefused`, set from that line when the failed command ran no test.
  It makes the result unjudged: no fixer turn is spent on it, and its halt reason names the config refusal.
- **One rerun in the landing verify gate.**
  `landingshed` runs the verify command once more when the first call refused on its config, and judges the rerun.
  The rerun starts on the current binary, which reads what a newer build wrote.
  A second refusal halts the producer's step with a halt reason that names the config refusal, as for any unjudged result, and spawns no fixer.
- **Reinterpretation rule widened.**
  `pattern/PATTERN-config-layers.md`, the `configreg.Reinterpretation` doc and the Reinterpretations section of `internal/configreg/doc.go`
  now allow a reinterpretation to move a value a hub pinned only by holding a whole per-name entry forward to a new template default, reporting each rewrite.
  That is the case `MoveWriterKeysToOwnScope` already implements.
  The pattern file also documents the build-skew refusal.
- Doc comments of the callers that name the unjudged result classes (`weaverengine`, `webstercli`, `websterengine`, `landingshed`, `hubgeom`) follow.

## Design decisions

- The older build is not made to tolerate unknown values.
  A config key it cannot read stays a refusal, since ignoring it would run the gate on a config the build misreads.
  The refusal is classed instead, so the driver hands the run to a fresh driver when a newer build is on disk.
- The newer-build test compares the writer file's revision and commit time with the running build's, like the stencil check.
  A running build with no commit time, or a missing or unparsable writer file, leaves the refusal as a plain config refusal.
- The writer file records the last build that committed the hub-wide config, whether or not the walk after the commit finished.
  A failed write is logged and leaves the file as it was.
- The kept limits are used only for the slot wait.
  The first load at the start of a call still refuses on a bad config.
- A config refusal in the landing verify gate is retried once, whatever `onFlakyPass` says, since no test ran and the rerun costs no test tier.

## Check by hand

- No integration run of the cross-build scenario (an older `gate test` running while a newer binary reconciles the hub) was done;
  the unit and integration tests simulate the writer file and the failed read.
- The class of a refusal by a newer build lags the config: a refusal on a hub whose config writer file does not yet exist,
  for example a hub no newer build has reconciled since this change, is not classed `build-skew`.
  Check that this gap is acceptable (`internal/configengine/newerbuild.go`).
- The `gatecli` wirings that hand the loaded limits to the pool, and print the refusal line,
  have only partial test coverage (`internal/gatecli/run.go`).

## Merge danger

**Door:** two-way
**Blast radius:** gate
