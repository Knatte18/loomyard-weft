---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go#reconcileHubWide
    summary: The build-skew class reads the build stamp, which ensure writes only after the whole walk and never after a skipped one, so a refusal while the pairs are walked, or after a skip, is still classed as a config at fault and halts as producer-hard-failure.
    fix: "In internal/configengine/newerbuild.go add `ConfigWriterPath(boardDir string) string`, returning `filepath.Join(ScratchDir(boardDir), \"config-writer.json\")` under a new named constant beside `buildStampName`. In internal/hubreconcile/walk.go#reconcileHubWide, once `bolt.PullThenCommitWritten` returns with no error and `res.Skipped == \"\"`, write `buildvcs.Running()` there as JSON with `fsx.AtomicWriteBytes`, logging a failed write as a warning. Make `configengine.RefusalOfNewerBuild` read that file in place of `BuildStampPath`. The writer file then names the newer build from the moment its hub-wide commit lands, not from the end of the walk. Keep the reading rules, extend `TestRefusalOfNewerBuild` to write the new file, and change the build-skew sentences in internal/configengine/doc.go and pattern/PATTERN-config-layers.md to name the build that last committed the hub-wide config."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/test_integration_test.go#TestGateTest_Scenario
    summary: No test pins the two gatecli wirings that carry the fix, the KeepLimits call at run.go:170 and the ConfigRefusalLine print at run.go:67; deleting either brings back the #362 failure, a slot-wait exit or a fixer charged for a config refusal, with every test green.
    fix: "In TestGateTest_Scenario's config-refusal row, assert that `gateslot.FindConfigRefusal(g.stdout.String())` returns ok true, and in the rows for an absent hub config and a worktree with no gate.yaml, that it returns ok false. For KeepLimits, add a row to the same scenario: a call that waits for a held slot while the hub gate.yaml is rewritten to a value the loader refuses; it gets the slot and exits as its tiers do. Unverified: whether the scenario's helpers can hold a slot and rewrite gate.yaml mid-wait. If they cannot, cover the wiring with the pin a cheaper broad test allows and name the gap."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/config.go#LoadConfig
    summary: A NewerBuildError wraps the refusal after withConfigWayForward has added its config fix, so the message names two ways forward that disagree, fix gate.yaml with lym config gate and run the current binary, which the #362 entry names as the defect.
    fix: "In LoadConfig's two refusal arms, call `configengine.RefusalOfNewerBuild(dirs, buildvcs.Running(), err)` on the bare error first. When `errors.As` finds a `*configengine.NewerBuildError` in the result, return it. Otherwise return the error wrapped as today: `withConfigWayForward` for the load arm and the unguided decode arm, unchanged for a guidedError. A guidedError's own clause stays inside the skew error, which NewerBuildError.Error already overrides by saying the config needs no fix."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/pool.go#readLimits
    summary: The kept-limits fallback warns on every acquire attempt, so an hour-long slot wait polling every two seconds writes about 1800 identical WARN lines.
    fix: "Add `warnedKept atomic.Bool` to Pool beside `kept`, and log the fallback warning in readLimits only when `p.warnedKept.CompareAndSwap(false, true)` succeeds. Reset it with `p.warnedKept.Store(false)` after a read that succeeds, so a later failure warns again."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubgeom/gateslots.go#GateSlots
    summary: The GateSlots doc still says a gate config that cannot be loaded surfaces at acquire as an error, which is false now for a pool that has read once or was told KeepLimits, long-lived pools such as the loom driver's slotted plan index included.
    fix: "Replace the doc's last sentence with: a gate config that cannot be loaded surfaces at acquire as an error naming each file in the stack while the pool holds no kept limits; once it holds some, from an earlier read or from Pool.KeepLimits, the acquire uses them and logs a warning."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/verifygate.go:364
    summary: Doc comments that list an unjudged result's kinds as a runner crash or a memory pressure stop leave out the config refusal that Result.Unjudged now includes.
    fix: "In internal/landingshed/verifygate.go, change the checkResult and checkHead doc sentences 'halting is set when the failed call's result is unjudged, a runner crash or a memory pressure stop' to 'unjudged: a runner crash, a memory pressure stop or a gate config refusal'. Change the same enumeration at internal/landingshed/finalize.go:723 and :1309, internal/landingshed/parentalign.go:125, internal/landingshed/fixerrun.go:67, internal/websterengine/verifygate.go:227, internal/webstercli/verify.go:7 and internal/weaverengine/verify.go:141. Unverified: these line numbers come from the affected-set fork's grep, not from a read in this review."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/friction/friction-template-reflection.md:48
    summary: The reflection stencil explains a build-skew halt only as a lym older than a board stencil it read; build-skew now also covers a config refusal on a hub a newer build reconciled.
    fix: "Widen the stencil's explanation to 'the run's lym was older than a board stencil or a config it read', matching the AnomalyBuildSkew doc in internal/loomengine/anomaly.go. Keep its instruction to drop such halts. Unverified: the stencil text comes from the affected-set fork's read of lines 44-52."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names `gate`, but the diff also changes how a loom halt is classed, how Finalize treats a refused landing call, and the stop the loomshed, webster and weaver sites make on a config refusal, which now stops terminally instead of going to a fixer."
    fix: "Change the `**Blast radius:**` line in _lym/landing/summary.md to `**Blast radius:** loom`."
---

### [MEDIUM] The build-skew class lags the config it explains

**Location:** `internal/hubreconcile/walk.go#reconcileHubWide`, read by `internal/configengine/newerbuild.go#RefusalOfNewerBuild`

**Issue:** `ensure` commits the hub-wide `gate.yaml` inside `walkHub`'s `reconcileHubWide`, then walks the prime and every pair, and calls `writeStamp` only at the end (`walk.go:90`). When the walk is skipped (`walk.go:85-88`), for example because a worktree is mid-merge, it never calls it. Until then the stamp names the older build, so `RefusalOfNewerBuild` returns the plain refusal. The gate test call itself is now covered by the kept limits. The in-process `read the verify command` read in `loomshed/verifygate.go:111`, the path of #364 and #366, is not: it still halts as `producer-hard-failure` in that window, and the fix the record asks for depends on that class. The scope fork's finding that the loom step got no retry is folded in here, since the build-skew handover to a fresh driver is the relief the diff chose for that path.

### [MEDIUM] gatecli's two wirings of the fix have no test

**Location:** `internal/gatecli/test_integration_test.go#TestGateTest_Scenario`

**Issue:** `pool_test.go` pins the pool's fallback, and `verify_crash_integration_test.go` pins the reading of the line. Nothing pins that `gate test` calls `KeepLimits` (`run.go:170`) or prints `ConfigRefusalLine` (`run.go:67`). The scenario test was changed only to read past the line. Both behaviours broke before (#362), so per the rubric each is a test-economy finding, MEDIUM at most.

### [LOW] A build-skew refusal still names the config fix

**Location:** `internal/gateslot/config.go#LoadConfig`

**Issue:** `withConfigWayForward` (`config.go:412-427`) adds "fix it with \"lym config gate\" from the prime" before `RefusalOfNewerBuild` wraps the error, so `NewerBuildError.Error` prints that fix ahead of its own way forward. The appended text says the config needs no fix, which limits the harm, but the message still holds both.

### [LOW] The fallback warning repeats on every poll

**Location:** `internal/gateslot/pool.go#readLimits`

**Issue:** `readLimits` runs at every acquire attempt and warns each time it falls back.

### [LOW] GateSlots doc is stale

**Location:** `internal/hubgeom/gateslots.go#GateSlots`

**Issue:** The doc promises an acquire-time error for a config that does not load, which the new fallback suppresses once limits are kept.

### [LOW] Lists of the unjudged kinds leave out the config refusal

**Location:** `internal/landingshed/verifygate.go:364`

**Issue:** The `halting` sentences in checkResult's and checkHead's doc, and the same list in other site docs, name only a runner crash and a memory pressure stop.

### [LOW] The reflection stencil's build-skew explanation is narrower than the class

**Location:** `contracts/stencils/friction/friction-template-reflection.md:48`

**Issue:** The stencil names only a board stencil as the source of a build skew.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes loom halt classing (`loomcli/halt.go`), Finalize's landing-gate behaviour (`landingshed/verifygate.go`), and the terminal stop that every `Unjudged` site makes, all beyond `gate`. The door, `two-way`, holds: the diff adds a stderr line a reader parses but changes no record or board format, no config meaning, deletes nothing and pushes nothing.

## Rejected

- code-tests F3, that LoadConfig's routing through RefusalOfNewerBuild is untested: in a test binary `buildvcs.Running()` carries no commit time, so LoadConfig can never class a refusal there without a new production seam. `TestRefusalOfNewerBuild` pins the classing, and the loomcli row pins the halt class.
- code-scope F2, that `lym config gate` does not reject `own`: the to-do assumed an invalid value, and `own` is a valid scope the newer build's `MoveWriterKeysToOwnScope` writes, so rejecting it would break the newer build.
- code-scope F3, that a second landing refusal still halts: the rerun is a fresh process on the on-disk binary, so a second refusal is a config that build refuses too, which needs the prime's fix; the goal's no-halt targets the skew a rerun clears.
- code-scope F1, the loom step's in-process read without a retry: merged into F1, the same gap in the build-skew relief.
