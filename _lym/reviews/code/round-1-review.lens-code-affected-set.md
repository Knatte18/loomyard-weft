```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each signature, output, file shape or behaviour the diff changes, find everything that calls, reads or asserts it, and report any member left wrong.

**Per change, the set found and whether it is covered:**

- **`loomengine.PlanTable` gains the `aheadSnapshots []string` parameter.**
  - Callers: `internal/loomcli/wiring.go:1157`, `internal/shuttleparity/seats.go:381`, `internal/loomengine/discussion_test.go:100`, and every call in `plan_test.go`. All are updated.
  - PlanTable's doc comment and the `loomengine/plan.go` file doc are updated.
  - Covered.
- **New `ahead_snapshots` marker and the `loom-fragment-plan-ahead` stencil.**
  - Embed and registry entry in `contracts/stencils/stencils.go`.
  - The marker tests in `markers_test.go` (top-level markers and marker positions).
  - The comment header of `loom-template-plan.md`.
  - The stencil is read through `stencilstore.Read` at call time, which meets PATTERN-stencil-ownership.
  - Covered.
- **New loomengine helpers `PlanAheadRecordAt`, `PlanAheadRecordLockAt` and `AheadSnapshotsAt`.**
  - The old Location forms now delegate to them.
  - Their existing callers (`loomcli/aheadwiring.go:29-31`, `battencli/dobbynotice.go:151`) need no change.
  - Covered.
- **`planparser.Plan.Ahead` and `AheadScope`.**
  - Readers: `checkPathMissing` (`validate.go:1268`), `resolvePass` (`planglyph.go:390`), and `Reparse` (`overlay.go:98`) keeps the field.
  - Docs: `planparser/doc.go`, `planglyph/doc.go`, and the doc comments of `checkPathMissing` and `resolvePass` are updated.
  - Covered.
- **`ValidatePlan` behaviour and `PlanContext.SkipAheadSnapshots`.**
  - Callers: `NewPlanGate` (`shedrecipe/entries_gate.go:237`), `ValidatePlanLensReview` (`entries_planwrite.go:129` and `loomcli/validate.go:299`), and plain `validate-plan` (`loomcli/validate.go:301`).
  - Docs: `loomshed/doc.go`, ValidatePlan's doc comment, and `contracts/specs/loom-plan-checks-spec.md` under `path-missing` and `glyph-not-found` are updated.
  - Not updated, all consistent with the summary's claim that they run against the tree alone:
    - the `--rework` mode (`ValidateReworkPlan`) and `--require-approved` (`PlanIndex.Validate`) of `validate-plan`;
    - `webster validate`, dispatch and `runplan/conflict.go`, which all run after Dependency-Await's merge;
    - the part gate, `partcheck.go:105` (the scope lens owns that one).
  - Covered.
- **Plan-Review answer key and snapshot context.**
  - The paragraph is added to `loom-rubric-plan-review.md`.
  - Readers of that rubric: Plan-Bouncer (`jacquard-recipe.yaml:210`), Plan-Burler-Review (`jacquard-recipe.yaml:287`) and twill lens review (`loomengine/twill.go:93`).
  - Covered.
- **New error paths in `AheadSnapshotDirs` and `aheadScope`.**
  - They surface through the Plan-Write table build (`loomcli/wiring.go:1157`) and through every plan gate and `validate-plan` mode listed above.
  - PATTERN-refusal-way-forward applies, and only the parse error carries a way forward (finding 1).
- **PATTERN-sole-parsers.**
  - The record is read only through `ReadPlanAhead` (`pattern/PATTERN-sole-parsers.md:110`).
  - The snapshot plan is read through `planparser.ParsePlan`.
  - Covered.
- **PATTERN-fabric-boundary.** The snapshot read is a plain file read of the worktree, with no git, so the rule is not touched.
- **Docs that describe the snapshots or `path-missing`.**
  - `docs/overview.md:1090` describes the snapshots but not who reads them, so it is still true.
  - `contracts/specs/loom-plan-spec.md:197` says a path's existence is "checked on disk at validation". This is a general statement, and the checks spec carries the exemption, so I judge it not wrong.
- **Commit messages.**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
  - The claims in the bodies of 870636458 and 5d257c9bf match the diff.
- **Declared PATTERN changes.** None are declared, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to check.

**Findings:**

1. **Severity: BLOCKING. Class: design.**
   - Location: `internal/loomshed/aheadscope.go:28-31, 37-39, 62-64`.
   - Summary: Three new errors reach loom verbs and gates with no `way forward:` clause and no test that reaches them. The PATTERN-refusal-way-forward constraint in the decision record names "an unreadable snapshot" explicitly.
     - "read the plan-ahead record" (line 30).
     - The snapshot-listing error from `snapshotSlugs` (line 38).
     - "list the snapshot plan in %s" (line 63).
   - They surface through the Plan-Write table build (`internal/loomcli/wiring.go:1157-1160`), `NewPlanGate` and every `lym loom validate-plan` mode that calls `ValidatePlan`.
   - Only the parse error at line 67 names a way forward and is reached by `TestValidatePlan_AheadSnapshotRead`.
   - Evidence: `pattern/PATTERN-refusal-way-forward.md:6-9`, and the record's Constraints bullet "PATTERN-refusal-way-forward: … an unreadable snapshot".
   - Caveat: this holds if an I/O fault counts as a refusal; the decision record's constraint suggests it does.

No other member of the affected set is left wrong.

**Tool calls:**
1. Grepped stencils and specs for `path-missing` and snapshot wording, plus the PATTERN background files, to find docs and rules the manifest did not cover.
2. Grepped `loom-plan-spec.md`, the rubric and `loomcli/doc.go` for `path-missing` and validate-plan wording, plus the callers of the old path helpers, to check for stale docs and callers.
3. Grepped plan-row stencils naming the decision record, plus the readers of the rubric stencil, to find the review and fixer sessions that read the rubric.
4. Grepped `docs/` and specs for statements about who reads the snapshots, to check for stale prose.
5. Read the `docs/overview.md` snapshot passage and the diff stat of `docs`, `PATTERN.md` and `pattern/`, to check doc accuracy and declared PATTERN changes.
