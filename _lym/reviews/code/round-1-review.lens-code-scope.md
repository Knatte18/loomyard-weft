```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points of the decision record.

**Decisions.** The record has two Goal points and no `Added after Discussion` entries.
- **G1:** render the `source` fix-scope rules by the hub's scoper, so a fixer under a scoper that refuses `--guards` is told a call without it.
- **G2:** give the fixer a way to hand an unbuildable `design` finding and its reason to the run's parent, and record the parent's ruling. Build it on the existing routing of `decision`-class findings and their rulings.

**Per change**
- **C1 → G1.** `Geometry.GuardsAccepted` (`internal/burlerengine/geometry.go`), `hubgeom.guardsAccepted` from `gateslot.LoadConfig(...).GoExtras()` (`internal/hubgeom/hubgeom.go`), and the hubgeom doc line.
- **C2 → G1.** `greenCallRule` and `fixScopeRules(p, guardsAccepted)` (`internal/burlerengine/prompt.go`). The rewritten paragraph in `internal/burlerengine/doc.go` is forced by C2. The `fixScopeRules(&amp;resolved, false)` call in `fix_test.go` is forced too, and the guard rows of `TestComposeFixPrompt_Conditions` test C2.
- **C3 → G1 and G2.** The `fixConditions` type, and `composeFixPrompt` taking it through `fix.go`. This is plumbing for both points. Its updated callers in `prompt_test.go` and `template_test.go` are forced.
- **C4 → G2.** `DispositionToParent`, the `ParseFixerReport` and `CheckFixerReport` admission, and `HandedToParent` (`internal/burlerengine/fixerreport.go`). The burlerengine doc lines and the new `TestCheckFixerReport` rows are forced by C4.
- **C5 → G2.** The `design_handoff` marker and `designHandoffRule`, plus the fix-step stencil edits: the marker, the disposition list and the `to-parent` rule. The optional-marker edits in `template_test.go` are forced by C5, and so is commit d1b12b31.
- **C6 → G2, "build on the existing routing".** The Bouncer's `decisionFindings` becomes `parentFindings`, with `handedFindings` added. `routeDecisions` and `renderDecisionDetail` carry the fixer's reason, and the bouncer decision fragment stencil changes. The file header comment and the new `TestBouncer_DecisionEscalation` subtest are forced by C6.
- **C7 → G2.** The escalation detail wording in `escalateUndecided` (`internal/shedadapters/bouncerdecision.go`). This is forced by C6, since the listed ids now include handed findings. The `wantDetailAlso` string edit in `bouncer_escalation_test.go` is forced in turn.
- **C8 → G2.** `sendHandedFindings`, called from `fixedExit` (`internal/shedadapters/burlerfix.go`), for producers that notify the parent directly. Its test subtest and the file header line are forced by C8.
- **C9 → G2, "record the parent's ruling".** `BuildRoundContext` marks a handed finding held (`internal/shedadapters/roundcontext.go`). Its new `TestBuildRoundContext` row is forced by C9.
- **C10 → G2, "record the parent's ruling".** `RecordInScopeContinue` accepts a handed id, and the `ErrInScopeFinding` text and comments change (`internal/shedadapters/circling.go`). The `TestRecordInScopeContinue` row and the `tt.ids` assertion are forced by C10.
- **C11 → forced by C6–C10.** The `internal/shedadapters/doc.go` paragraph.

**Per decision**
- **G1** is built by C1, C2 and C3.
- **G2** is built by C3 through C10.

**Findings**

None. Every change traces to G1 or G2, or is an edit that a traced change forces. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Both Goal points have changes that build them, so I raise no scope finding. Whether those changes are complete is for the other lenses: whether every path that keys on `ClassDecision` (refusal check, carry-over, CLI help, arbiter stencil) needed the same treatment is the affected-set and correctness lenses' call. The standalone `BurlerGeometry`, which leaves `GuardsAccepted` false, is likewise not a scope question.

Tool calls: none. Everything I needed was already in my context.
