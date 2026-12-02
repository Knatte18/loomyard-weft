```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** For each change: what reads, calls or describes it, and whether the diff covers it.

1. **`Pool.KeepLimits` and the kept-limits fallback (gateslot/pool.go).** Affected: the `gateslot/doc.go` pool paragraph (updated), the pool.go comments at :63 and :104 ("read at every acquire", still true), the `hubgeom.GateSlots` doc comment (**not covered, F1**), the callers of `hubgeom.GateSlots` (all compile unchanged; only gatecli/run.go calls KeepLimits), and `pool_test.go` (covered).
2. **`loadGate`'s fifth result.** Affected: run.go (covered) and cardfixer.go:168 (covered, discards it).
3. **`ConfigRefusalLine` / `FindConfigRefusal`, and the line closing a refused call.** Affected: the gatecli doc (covered), the gateslot "Watchdog and timeout lines" doc (covered), `watchdogline_test` (covered), and `TestGateTest_Scenario`, whose envelope parse is adjusted (covered).
4. **`verifytree.Result.ConfigRefused`, and `Unjudged` widened.** Affected:
   - the verifytree doc, `UnjudgedStop` and `UnjudgedAdvice` (covered);
   - the consumers that branch on `Unjudged`: landingshed verifygate/finalize_batch, loomshed verifygate/redfirstgate, websterengine, weaverengine and webstercli. Their code is right; their doc comments are **not covered, F2**;
   - the integration test (covered).
5. **The landing `checkResult` rerun.** Affected: the landingshed doc and the checkResult doc (covered, except the `halting` sentence at verifygate.go:364, part of F2) and `verifygate_test` (covered).
6. **`configengine.NewerBuildError` / `RefusalOfNewerBuild` / `BuildStampPath`.** Affected: the configengine doc (covered), hubreconcile `StampPath` (covered), the stamp format (`stamp` embeds `buildvcs.Identity` with `vcs_revision`/`vcs_time`, which match the reader), and `gateslot.LoadConfig` with its doc (covered).
7. **Halt build-skew classing.** Affected: the loomcli doc, halt.go, the `haltNote` field doc, the loomengine anomaly docs and `halt_test` (covered). The reflection stencil is **not covered, F3**.
8. **Reinterpretation rule widening.** Affected: the PATTERN-config-layers background, `configreg.Reinterpretation`, the configreg doc and `MoveWriterKeysToOwnScope` (all covered and consistent). The PATTERN.md index line still fits.
9. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.
10. **Commit messages.** The three Root-Cause trailers each name a defect the diff touches. There are no Pattern-Departure or Loosened-Check trailers. The scenario test's change in envelope parsing is a re-targeting, not a loosening.

**Findings**

- **F1 — LOW, consistency, `internal/hubgeom/gateslots.go:17-18`.** The `GateSlots` doc still says a gate config that cannot be loaded "surfaces at acquire as an error". After this diff, a pool that has read once, or was told `KeepLimits`, falls back to the kept limits with a warning, so that sentence is false for every such pool. The long-lived ones include the loom driver's slotted plan index (`loomcli/wiring.go:464`) and drift. Evidence: gateslots.go:17-18 against pool.go `readLimits` in the diff.
  - Fix: say that a failed load surfaces as an error only when the pool holds no kept limits, and otherwise warns and keeps them.
- **F2 — LOW, consistency, `internal/landingshed/verifygate.go:364`.** The doc comments that list the unjudged kinds as "a runner crash or a memory pressure stop" now leave out the config refusal, which `Unjudged` includes. Sites:
  - landingshed/verifygate.go:364 and :466, the `halting` sentence in `checkResult`'s doc block, which the diff edits elsewhere;
  - landingshed/finalize.go:723 and :1309;
  - landingshed/parentalign.go:125;
  - landingshed/fixerrun.go:67;
  - websterengine/verifygate.go:227;
  - webstercli/verify.go:7;
  - weaverengine/verify.go:141;
  - gateslot/doc.go:177 (the diff adds the next sentence, so this one may stand).

  Evidence: grep hits at those lines; verify.go:129 `Unjudged`.
  - Fix: name the result as unjudged, or add "or a gate config refusal". At minimum, fix the two lines in checkResult/checkHead's doc in the file the diff already edits.
- **F3 — LOW, consistency, `contracts/stencils/friction/friction-template-reflection.md:48`.** The reflection stencil explains a `build-skew` halt as "the run's lym was older than a board stencil it read". After this diff a `build-skew` halt also covers a config refusal on a hub a newer build reconciled (loomcli/doc.go, loomengine/anomaly.go). The stencil's explanation is incomplete, though its instruction to drop such halts stays correct. Evidence: stencil lines 48-50; anomaly.go `AnomalyBuildSkew` doc in the diff.
  - Fix: widen to "older than a board stencil or a config it read", matching `AnomalyBuildSkew`.

**Tool calls**

1. Grep for docs stating the pool reads at every acquire, the unjudged kinds in pattern/contracts, and the PATTERN.md index lines. The manifest did not cover the docs that describe these behaviours.
2. Grep for rule docs and Go files enumerating the unjudged kinds. Needed to find stale enumerations outside the diff.
3. Line-level grep of those enumerations, plus PATTERN-gate-slot's gate-fixer rule, to get exact locations.
4. Grep of contracts/pattern for `build-skew`, to find specs and stencils describing the anomaly.
5. Read of the reflection stencil's lines 44-52, to confirm its wording.

No throwaway repositories were created.
