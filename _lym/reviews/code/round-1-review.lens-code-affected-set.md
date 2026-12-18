```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, the callers, readers, docs, stencils and fixtures it affects, and whether the diff updated them.

**Per change: what it affects, covered or not**

- **`Geometry.GuardsAccepted` and `greenCallRule`/`fixScopeRules(p, guardsAccepted)`**
  - Covered:
    - `internal/burlerengine/fix.go:188`, `fix_test.go:208`, `template_test.go:323`, `prompt_test.go` and `doc.go:222-227` are updated.
    - `hubgeom.burlerGeometry` sets the field.
  - Not set, but the default is correct:
    - `internal/standalonegeom/burlergeom.go:22` and `internal/shuttleparity/seats.go:323` leave the field false.
    - A standalone session therefore gets the call without the flag, which is safe.
  - Covered: no other fixer-facing text names `gate test --guards`. A grep of `contracts/` and `internal/` outside tests finds only `geometry.go` and `prompt.go`.
- **`DispositionToParent`, the `ParseFixerReport` and `CheckFixerReport` messages, and `HandedToParent`**
  - Covered: `fixerreport_test.go`, `doc.go:88-93` and `doc.go:178-188`, and `burler-step-fix.md:140-146`.
  - Not covered:
    - `burler-step-fix.md` still lists the report's prose sections without one for handed findings.
    - The fix step's older "real tradeoff that belongs to the run's parent … deferred" paragraph sits beside the new rule (F4).
- **`design_handoff` marker**
  - Covered: `template_test.go` (optional marker lists and the empty render), `fix_test.go:211` and the stencil header comment.
- **`parentFindings` / `routeDecisions` / `renderDecisionDetail` and the bouncer decision fragment**
  - Covered: `bouncer_decision_test.go` and `bouncer-fragment-decision.md:9-11`.
  - The `escalateUndecided` detail wording changed, and `bouncer_escalation_test.go:539` is updated to match.
  - Not covered: the docs and specs that describe `escalate_decisions` (F3).
- **`RecordInScopeContinue` accepting a handed id, and the `ErrInScopeFinding` wording**
  - Covered: `circling_test.go` and the `circling.go` comments.
  - Not covered:
    - The `lym loom circling continue --in-scope` help text and flag usage, and the loomcli package doc.
    - The arbiter and run-parent stencils, and the arbiter prompt (F1).
    - The loomcli test fakes, which still use the old message (F5).
- **`BuildRoundContext` Held for a handed finding**
  - Covered: `roundcontext_test.go` and the `shedadapters/doc.go` paragraph.
  - Not covered: the `PriorFinding.Held` doc and the `RunOpts.DecisionsRouted` doc (F2).
- **`sendHandedFindings`**
  - Covered: `burlerfix_test.go`, the file header and the `fixedExit` doc.
- **PATTERN rules**
  - No PATTERN changes were declared.
  - The new refusal names its way forward (PATTERN-refusal-way-forward).
  - The fixer-report is still read only through `ParseFixerReport` (PATTERN-sole-parsers).
- **Commit messages**
  - Both feature commits carry `Root-Cause:` trailers that name the defect, not a symptom.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed. In `circling_test.go:415`, the change from `[D1]` to `tt.ids` is no looser for the existing rows, whose ids are `[D1]`.

**Findings**

**F1: MEDIUM, consistency**
- Location: `internal/loomcli/circling.go:731-733`
- Every text that tells the arbiter, the parent or the CLI user what `--in-scope` takes still says "decision-class finding". `RecordInScopeContinue` now also accepts a design finding the fixer handed over, and handed findings now reach the decision escalation.
- Because of this, the arbiter would leave a handed finding out of its `--in-scope` list.
- Evidence:
  - `internal/loomcli/circling.go:731-733` and `:747` (help text and flag usage)
  - `internal/loomcli/doc.go:163`
  - `internal/loomcli/arbiterprompt.go:22`
  - `contracts/stencils/loom/loom-template-arbiter.md:78` and `:132` ("for each open decision-class finding your ruling leaves to the fixer")
  - `contracts/stencils/parent/parent-directive-run-parent.md:16`
- This one gap repeats across these texts, so it is filed once.

**F2: LOW, consistency**
- Location: `internal/burlerengine/roundcheck.go:45`
- `PriorFinding.Held` is still documented as "a decision-class finding of a round that routed its decisions". `BuildRoundContext` now also holds a design finding the fixer handed over.
- The `RunOpts.DecisionsRouted` docs still describe only decision-class routing, although the field now also decides whether `to-parent` is allowed.
- Evidence: `roundcheck.go:45`, `profile.go:143-144` and `burlerengine/doc.go:81`.

**F3: LOW, consistency**
- Location: `contracts/specs/shed-recipe-spec.md:116-133`
- The spec for `escalate_decisions` and `decisions_escalated` says only a round "whose review holds a `decision`-class finding" escalates with cause `decision`. A design finding the fixer handed over now escalates the same way.
- The shipped recipe comments say the same, for example `contracts/recipes/arras-recipe.yaml:432-435` and `:521-523`.
- Evidence: `shed-recipe-spec.md:116-117` and `:133`.

**F4: LOW, consistency**
- Location: `contracts/stencils/burler/burler-step-fix.md:51-54` and `:150`
- The new rule says a design finding no fix round can build goes to the parent "instead of being deferred".
- An earlier paragraph still sends "a decision on a real tradeoff that belongs to the run's parent" to the deferred section, with no exception for routed rounds.
- The list of report sections (Disputed, deferred, Rulings) gives handed findings no section.
- Evidence: `burler-step-fix.md:51-54` and `:150`, as read in the stencil and in diff piece 002, line 38.

**F5: NIT, consistency**
- Location: `internal/loomcli/circling_test.go:413`
- The fake `ErrInScopeFinding` errors still use the old wording "while round 4's decision-class findings are f1". `RecordInScopeContinue` now writes "findings the parent rules on are".
- The tests pass, but the fixture no longer matches what the real code emits.
- Evidence: `circling_test.go:413`, `:501` and `:524`, against `shedadapters/circling.go:369` in the diff.

**Tool calls**
1. Grepped for the dispositions list, the in-scope message and fixer `--guards` text outside burlerengine, because the manifest did not cover docs, stencils or loomcli fixtures.
2. Grepped for every `gate test --guards` site, for specs and pattern files naming dispositions, and for twill disposition docs, to find every affected doc.
3. Read the bouncer decision fragment, the arbiter stencil lines and the `profile.go` and `doc.go` `DecisionsRouted` docs, because the manifest held only grep hits for them.

I created no throwaway repository.
