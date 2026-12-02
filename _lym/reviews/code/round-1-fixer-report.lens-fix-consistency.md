```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F8 change set for stale cross-references and twins left unchanged.

**Findings**

1. **LOW**: `_lym/landing/summary.md:44` and `:57` still describe the old stamp-based design.
   - Line 44 reads "The stamp is per machine and names the build that last reconciled on this machine." The classing now reads the config writer file, which names the build that last committed the hub-wide config.
   - Line 57 describes the `TestRefusalOfNewerBuild` table as covering "a missing or malformed stamp". The test now writes the config writer file.
   - Only the line 22 paragraph was updated. The summary is a human-read description, so this is wording drift and nothing breaks.
   - Fix: reword both lines to name the config writer file, then run `lym loom validate-description`.

2. **LOW**: `summary.md` does not record the F1–F4 behaviour changes, and its Tests list omits the new assertions.
   - `readLimits` now warns once per run of failed reads. The summary still says the pool "logs a warning" on a failed read (line 16).
   - A build-skew refusal no longer carries the config fix (F3).
   - The Tests list leaves out the new hubreconcile assertions and the gatecli config-refusal-line assertions.
   - Evidence: `internal/gateslot/pool.go` (`warnedKept`) and `internal/gateslot/config.go` (`classRefusal`).
   - Fix: add one sentence each and the missing test entries.

3. **LOW**: the `BuildStampPath` doc comment in `internal/configengine/newerbuild.go:18-19` still reads "naming the lym build that last reconciled the hub's config on this machine". The stamp is now used only for the walk's currency check, since `hubreconcile.StampPath` is its only remaining caller. The sentence stays true, but a reader of `newerbuild.go` could still take the stamp for the classing source. Fix: add one clause saying the stamp does not class refusals.

I found no stale twin elsewhere. The other `*.go`, pattern and contracts docs mention no stamp-based classing. The `AnomalyBuildSkew` doc in `internal/loomengine/anomaly.go` was not among the files grepped; I did not read it.

**Tool calls**
- 1 `Bash`: grep for `stamp`, `RefusalOfNewerBuild` and `BuildStampPath` across the build-skew docs and `_lym/landing`. My context had no search of docs outside the files the fixer read.

No throwaway repositories created.
