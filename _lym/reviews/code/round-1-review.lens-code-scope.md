```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points of the decision record and each goal point to the changes that build it.

**Goal points** (the record is the answer key on its own and has no `Added after Discussion` entries):
- G1 (#362): make a config that a newer build reconciled detectably newer, and class the refusal `build-skew`.
- G2 (#362, the alternative): `gate test` reads its gate config once, at its start.
- G3 (#362): no fixer attempt charged, and no halt for a human, on a config load error.
- G4 / G6 (#364, #365): find where scope `own` came from and which writer produced it.
- G5 (#364): make the config read tolerant of a concurrent rewrite, or have the loom step retry the gate read once before it halts the run.
- G7 (#365): validate gate scopes at gate start, before any tier runs.
- G8 (#365, #366, phrased "consider"): flag an invalid scope in `lym doctor` or Preflight.
- G9 (#366): make `lym config gate` reject or migrate `own` when it is set.
- G10 (`reinterpret-forward-to-default`): widen the reinterpretation rule, the `Reinterpretation` type doc and the configreg Reinterpretations doc.

**Changes → decision**
- C1, `Pool.kept`/`KeepLimits`/`readLimits` fallback, the `exe.pool.KeepLimits` call in `gatecli/run.go`, the gateslot and gatecli doc lines, `pool_test.go`: traces to G2, and to G5's "tolerant read" half for `gate test`.
- C2, `configengine/newerbuild.go` with its test and the doc section, the `RefusalOfNewerBuild` wrapping in `gateslot.LoadConfig`, `loomcli` halt `BuildSkew`, the anomaly doc and the `halt_test.go` row: traces to G1.
- C3, `ConfigRefusalLine`/`FindConfigRefusal`, `loadGate`'s `loadErr` (and the `cardfixer.go` caller it forces), `verifytree.ConfigRefused` and `Unjudged`, the landingshed `checkResult` rerun with its doc and tests, the verifytree test row, the gatecli scenario-test fix: traces to G3, and to G5's "retry once" half at the landing site.
- C4, `hubreconcile.StampPath` delegating to `configengine.BuildStampPath`: forced by C2, since one constant now names the stamp.
- C5, the first paragraph of the `PATTERN-config-layers.md` rule change, `configreg.go` and `configreg/doc.go`: traces to G10.
- C6, the build-skew paragraph in `PATTERN-config-layers.md`: forced by C2, the rule document for config layers.
- C7, commit a60998e7 (comment line breaks): forced; it lints C1–C6's own comments.
- No change is unrequested scope.

**Decision → changes**
- G1: C2.
- G2: C1.
- G3: C3 at the landing site. The other sites now stop with no fixer, through `Unjudged`. A second refusal still halts at `LandingStopPrefix`, and that halt needs a human.
- G4 / G6: no code change. The change description answers it as diagnosis: `own` is a newer build's value, written by `MoveWriterKeysToOwnScope`.
- G5: partly. The tolerant read is built for `gate test` (C1) and the retry for the landing site (C3). Nothing is built for the loom step's own in-process gate read (`read the verify command`).
- G7: nothing new. `loadGate` already ran before any tier, and C1 removes the late re-read.
- G8: none. It was phrased "consider", so it is optional.
- G9: none. The change description declares it out.
- G10: C5.

**Findings**

1. MEDIUM, class `scope`. Location: `internal/loomshed/verifygate.go:109-112`, with the `command` closure at `internal/shedrecipe/entries_gate.go:299`.
   - Summary: G5 (#364) asks the loom step to retry the gate read once before it halts the run, or to read the config tolerantly. The loom verify gate's in-process `command()` read still fails the step on its first refusal, with no retry.
   - The only relief is the `build-skew` class (C2). That class depends on the build stamp already naming the newer build when the refusal happens.
   - `hubreconcile` writes the stamp only after the whole walk (`internal/hubreconcile/walk.go:90`), and never when the walk is skipped. In the race the issues report, a refusal two seconds after the config commit, the halt can still come out as `producer-hard-failure`, the outcome #364 and #366 report.
   - Evidence: `loomshed/verifygate.go:109-111` returns the error straight away. The diff adds a rerun only in `landingshed/verifygate.go:385-390`.

2. LOW, class `scope`. Location: `internal/gateslot/config.go` / `lym config gate`, and the board entry's #366 "To do".
   - Summary: G9 (make `lym config gate` reject or migrate `own` when set) is built by no change. The change description sets it aside as moot, since `own` is valid for the newer build. No `Added after Discussion` entry records that ruling.
   - Evidence: the "Design decisions" bullet of `_lym/landing/summary.md`, and `decision-record.md:120`.

3. LOW, class `scope`. Location: `internal/landingshed/verifygate.go:385-401`.
   - Summary: G3 says not to halt for a human on a config load error. A landing call that refuses twice still halts the row with `LandingStopPrefix`.
   - The other `Unjudged` sites now halt as terminal on the first refusal, with no rerun: loomshed `Terminal` at `loomshed/verifygate.go:204`, and the webster and weaver sites.
   - This is defensible, because those sites already run a fresh `lym` process, but the record does not license it.
   - Evidence: `verifygate.go:401`, the `halting` return; `loomshed/verifygate.go:204`.

I created no throwaway repositories.

Tool calls:
1. `grep` for the callers of `NewVerifyGate` and the verify-command seam: to find the source of loomshed's `command()`, which the manifest lacked.
2. `sed internal/shedrecipe/entries_gate.go:280-305`: to confirm the `command` closure runs `env.VerifyCommand` in the driver process with no retry.
