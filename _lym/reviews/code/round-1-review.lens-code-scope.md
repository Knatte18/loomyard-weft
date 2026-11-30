```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points and the record's `Added after Discussion` entries.

**Per change:**
- **C1. The ahead scope in `planparser`:** `ahead.go` (`AheadScope`, `AheadCreates`, `Creates`, `CreatesPath`), the `Plan.Ahead` field, `Reparse` keeping the scope, the `path-missing` satisfied clause and the doc section. Traces to G4.
- **C2. The `resolvePass` exclusion in `planglyph`,** with its doc line. Traces to G4.
- **C3. The snapshot reads in `loomshed`:** `aheadscope.go` (`AheadSnapshotDirs`, `aheadScope`), the `ValidatePlan` hook that sets `plan.Ahead`, and the doc lines. Traces to G4 and, through `AheadSnapshotDirs`, to G1.
- **C4. `PlanContext.SkipAheadSnapshots`.** Traces to G5, the Exports switch.
- **C5. The `loomengine` anchor-path forms** (`PlanAheadRecordAt`, `PlanAheadRecordLockAt`, `AheadSnapshotsAt`). Forced by C3, since the gate holds an anchor path rather than a location.
- **C6. The Plan-Write prompt:** the `PlanTable` `aheadSnapshots` parameter, `aheadSnapshotsBlock`, the `planAheadStencil` constant, the new `loom-fragment-plan-ahead.md`, the `ahead_snapshots` marker in `loom-template-plan.md`, and the `stencils.go` embed and registry entry. Traces to G1 and G3.
- **C7. The `loomcli/wiring.go` call into `AheadSnapshotDirs`.** Forced by C6, and it delivers G1's "only while not merged".
- **C8. The `PlanTable` call sites** in `shuttleparity/seats.go`, `discussion_test.go` and `plan_test.go`. Forced by C6.
- **C9. The Plan-Review rubric paragraph** in `loom-rubric-plan-review.md`. Traces to G2.
- **C10. The `loom-plan-checks-spec.md` lines.** Forced by C1 and C2, which change the documented checks.
- **C11. Tests:** `aheadscope_test.go`, `ahead_test.go`, `TestValidateFormat_AheadScope`, the `plan_test` snapshot case and the `markers_test` rows. Forced by C1–C6.

No change traces to nothing, and no unrequested scope was found.

**Per decision:**
- **G1, Plan-Write's table and template gain the snapshot directories while the record is unmerged, as design context and never scope:** built by C6 and C7, with C3's `AheadSnapshotDirs`.
- **G2, the Plan-Review profile keeps the decision record as its answer key, with the snapshots as context:** built by C9.
- **G3, the stencil tells the writer to cite a dependency's created symbol by its plain glyph:** built by C6, the fragment's last two lines.
- **G4, the plan gate reads what a snapshot plan creates as present while the record is unmerged:** built by C1, C2 and C3 for the Plan-Write gate, the lens-review gate and `lym loom validate-plan`. It is not built for the split-plan part gate; see finding 1.
- **G5, the Exports switch:** built by C4.
- **Added after Discussion (parent), "The bare 'Not for now' bullet cuts nothing":** no change builds it, and none is needed. It cuts nothing and edits only the record's Open risks.
- **Added after Discussion (arbiter), "The entry's 'Not for now' bullet cuts nothing":** the same. It acts on the record and the support log only.
- **Added after Discussion (arbiter), "Discussion review accepted at round 3…":** no change builds it. The two requirements it adds are D2's snapshot-wait bound under Run-Shed respawns and D5 step 8's Stuck ways forward. Both belong to other parts of the Sketch; this part "builds every bullet of D4", so I raise no finding.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/loomshed/partcheck.go:105-107` (`checkPartPlan`).
   - Summary: G4's plan-gate exemption is not applied on the split-plan path.
   - Detail: `checkPartPlan` sets `plan.Part`, then calls `index.ValidateFormat` directly and never sets `plan.Ahead`. So on a plan-ahead run with `tapestry.plan.split` on, every part card that names a file or member a dependency creates still fails `path-missing` or `glyph-not-found` at its part gate (`NewPartPlanGate`, `partcheck.go:161-171`, and `lym loom validate-plan --part`).
   - The Goal asks for "the plan gate reading a ref as present when a snapshot plan creates it" with no split exception. The change description's Design decisions bullet ("The split-plan part gate and the Parts-Plan-Write prompt do not read the snapshots in this change") admits the gap. No trailer or added entry licenses it.
   - Evidence: `internal/loomshed/partcheck.go:105-107` and `:161-171`; `_lym/landing/summary.md:49`; `contracts/recipes/jacquard-recipe.yaml:19-21`, which shows the part rows run in place of Plan-Write's gate when split is on.

Tool calls:
- grep in `internal/loomshed` and `internal/shedrecipe` for `ValidatePart`, `NewPartPlanGate` and `checkPartPlan`: the manifest held `checkPartPlan`'s body but not which gates call it.
