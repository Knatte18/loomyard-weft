---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncerdecision.go#escalateUndecided
    summary: "A BLOCKING design finding the fixer handed to the parent escalates with cause budget inside the soft-cap window, so its reason never reaches the parent and the in-scope ruling is refused"
    fix: "In `escalateUndecided`, keep cause decision when the round holds a handed finding: before the soft-cap branch, read `handedFindings(b.cfg.RunDir, round, findings)` and skip the switch to `EscalationBudget` when it is non-empty, so `escalateDecision` renders the decision fragment with the fixer's reason. The open BLOCKING entries of other classes still reach the brief through `decisionRefusal`, which the fragment prints. Do not try to leave the handed finding out of `blockingEscalationDetail` by id: a ledger entry records no review id (see the comment on `addDecisionAcceptFindings` in `bouncercarryover.go`), so a key-to-id match is not available. Add a row to `TestBouncer_DecisionEscalation` with `BlockingEscalates` on, a round in the soft-cap window, an open BLOCKING design ledger entry and a fixer-report handing F1 over, asserting cause decision and the reason in the brief. Unverified: which fixture knobs of `decisionBouncerFor` open the soft-cap window."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/roundcontext.go#BuildRoundContext
    summary: "The hold on a handed design finding lasts one round: the next review carries it as design, the next fixer gets it as ordinary work, and unless that fixer hands it over again the hold and the escalation lapse with no ruling"
    fix: "In `BuildRoundContext`, mark a finding of round-1 held when it was handed in round-1's fixer-report or when its `Carries` chain leads to a finding handed in an earlier routed round. Walk the chain by reading each earlier round's review and fixer-report through `roundReviewPath`, `roundFixerReportPath` and `burlerengine.HandedToParent`, stopping at a finding with no `Carries`. Apply the same chain test in `parentFindings` (bouncerdecision.go) and in `RecordInScopeContinue` (circling.go), so a carried handed finding stays one the parent rules on. Add a `TestBuildRoundContext` row where round 1 hands F1 over, round 2's review carries it as F3 with `carries: F1` and round 2's fixer defers it, asserting F3 is held in round 3's context."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/circling.go:731
    summary: "Every text that tells the arbiter, the parent or a CLI user what `--in-scope` takes still names decision-class findings only, though `RecordInScopeContinue` now also takes a design finding the fixer handed over"
    fix: "Reword each of these to name the findings the parent rules on, a decision-class finding or a design finding the round's fixer handed over: the `--in-scope` help in `internal/loomcli/circling.go:731-733`, its flag usage at `:747` and the `inScope` comments at `:90` and `:140`; `internal/loomcli/doc.go:163`; `internal/loomcli/arbiterprompt.go:22`; `contracts/stencils/loom/loom-template-arbiter.md:78` and `:132`; and `contracts/stencils/parent/parent-directive-run-parent.md:16`."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description calls the door two-way, but the diff adds a fixer-report disposition that an older binary's `ParseFixerReport` refuses, and the fixer-report is a tracked run record"
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, set the line to `**Door:** one-way`. In the description's prose, state that a fixer-report holding `to-parent` cannot be read by a binary without this change, so a revert, or a run taken over by such a binary, refuses that round's report."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/hubgeom/hubgeom_test.go#TestBurlerGeometry
    summary: "No test pins the wiring from the hub's gate config to `Geometry.GuardsAccepted`, which is the fix for the reported refusal; only the prompt rendering under a hand-set flag is tested"
    fix: "Add rows to `TestBurlerGeometry` asserting `burlerGeometry(l, false).GuardsAccepted` is true under a gate config whose scoper is `go` and false under scoper `none`, and false when no gate config is written. Unverified: whether the hub fixture this test builds writes a gate config, and through which hubforge option the scoper is set; read `TestBurlerGeometry`'s setup at `internal/hubgeom/hubgeom_test.go:268` first."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/burlerengine/roundcheck.go:45
    summary: "The docs of `PriorFinding.Held` and `RunOpts.DecisionsRouted` still describe decision-class findings only"
    fix: "Reword `PriorFinding.Held` at `internal/burlerengine/roundcheck.go:45` to mark a finding the parent rules on, a decision-class finding or a design finding the fixer handed over, of a round that routed findings to the parent. Extend the `DecisionsRouted` docs at `internal/burlerengine/profile.go:143-144` and `internal/burlerengine/doc.go:81` to say the flag also lets the fixer hand a design finding to the parent."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:116
    summary: "The recipe spec and the shipped recipe comments say only a review holding a decision-class finding escalates with cause decision, though a handed design finding now does too"
    fix: "In `contracts/specs/shed-recipe-spec.md:116-133`, name the design findings a round's fixer handed to the parent beside the decision-class findings in the `escalate_decisions` and `decisions_escalated` paragraphs. Update the matching comments on the `escalate_decisions` and `decisions_escalated` keys in each shipped recipe under `contracts/recipes/`."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/burler/burler-step-fix.md:150
    summary: "The fixer-report rule lists prose sections for disputed, deferred and ruling entries but none for handed findings, and the earlier paragraph still sends every parent decision to the deferred section"
    fix: "In `contracts/stencils/burler/burler-step-fix.md`, add a `Handed to the parent` section (empty if none) to the list of prose sections below the frontmatter. In the paragraph on a real tradeoff that belongs to the run's parent, add that a `design` finding no fix round can build follows the hand-over rule below it where that rule is rendered."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/circling_test.go:413
    summary: "The loomcli test fakes still build `ErrInScopeFinding` errors with the old wording, which `RecordInScopeContinue` no longer emits"
    fix: "In `internal/loomcli/circling_test.go:413`, `:501` and `:524`, replace `decision-class findings are` with `findings the parent rules on are` in the fake errors and in the expected substrings."
---

### [MEDIUM] A handed BLOCKING design finding escalates with cause budget in the soft-cap window

**Location:** `internal/shedadapters/bouncerdecision.go#escalateUndecided`
**Issue:** `escalateUndecided` calls `blockingEscalationDetail(round, burlerengine.ClassDecision)`, which leaves out only decision-class ledger entries.
A handed finding stays class `design`, so a BLOCKING one with an open ledger entry switches the round to cause budget inside the soft-cap window.
That brief lists ids only, so the fixer's reason and the decision fragment never reach the parent.
`RecordInScopeContinue` then refuses an in-scope ruling with `ErrInScopeCause`.
The added test covers a CONTINUE round outside that window only.

### [MEDIUM] The hold on a handed design finding lapses after one round

**Location:** `internal/shedadapters/roundcontext.go#BuildRoundContext`
**Issue:** `isHanded` reads only round-1's fixer-report.
The next review carries the finding with class `design`, and `Fix` withholds only decision-class findings (`internal/burlerengine/fix.go:144-145`), so the next fixer gets it as ordinary work and is not told it is with the parent.
A fixer that defers or fixes it instead of handing it over again ends the hold, the Bouncer's escalation and the held rule's demand for a quoted entry, with no ruling recorded.
The rule text the diff renders says "the next round's review holds it until a recorded entry answers it", which holds only for one round.

### [MEDIUM] `--in-scope` texts still name decision-class findings only

**Location:** `internal/loomcli/circling.go:731`
**Issue:** `RecordInScopeContinue` accepts a handed design finding's id, but the CLI help, the flag usage, the loomcli package doc, the arbiter prompt and the arbiter and run-parent stencils still say the flag takes a decision-class finding.
An arbiter following its stencil leaves a handed finding out of its `--in-scope` list.

### [MEDIUM] The door is called two-way over a widened record vocabulary

**Location:** `_lym/landing/summary.md`
**Issue:** `ParseFixerReport` refuses any disposition outside its legal set, and this diff adds `to-parent` to that set.
The fixer-report sits in the tracked run directory, so a binary without this change refuses a report holding `to-parent`: after a revert, or on a run another machine's older lym takes over.
The rubric counts a record format another binary reads as a reason a two-way call fails.

### [LOW] The config-to-flag wiring of `GuardsAccepted` has no test

**Location:** `internal/hubgeom/hubgeom_test.go#TestBurlerGeometry`
**Issue:** `TestComposeFixPrompt_Conditions` sets `guardsAccepted` by hand.
Nothing asserts that `hubgeom.guardsAccepted` reads `true` under scoper `go` and `false` under `none`, which is the behaviour whose absence caused the reported refusal.

### [LOW] `Held` and `DecisionsRouted` docs describe decision-class findings only

**Location:** `internal/burlerengine/roundcheck.go:45`
**Issue:** `BuildRoundContext` now marks a handed design finding held, and `DecisionsRouted` now also decides whether `to-parent` is admitted, but both docs still speak of decision-class findings alone.

### [LOW] The recipe spec and recipe comments describe the old escalation set

**Location:** `contracts/specs/shed-recipe-spec.md:116`
**Issue:** The spec of `escalate_decisions` and `decisions_escalated` says a round escalates with cause decision when its review holds a decision-class finding.
A handed design finding now escalates the same way.

### [LOW] The fix step has no report section for handed findings

**Location:** `contracts/stencils/burler/burler-step-fix.md:150`
**Issue:** The report's prose sections are listed as changes, `Disputed`, deferred and `Rulings`, with none for a `to-parent` entry.
The earlier paragraph on decisions that belong to the run's parent still routes every such finding to the deferred section, without pointing at the new hand-over rule.

### [NIT] loomcli fakes keep the old in-scope refusal wording

**Location:** `internal/loomcli/circling_test.go:413`
**Issue:** The fakes build `ErrInScopeFinding` errors with wording `RecordInScopeContinue` no longer writes, so the fixture no longer matches the real message.

## Rejected

- A parent `accept` over a BLOCKING handed finding is refused by `refusalLeavingOut(..., ClassDecision)`: the change description declares this as a design decision, and the continue route with a recorded entry lets the parent rule the finding out. Only the soft-cap path, where the reason and the in-scope route are lost, is kept, as F1.
- `sendHandedFindings` sending twice or dropping a finding on a fix exit: a gate exhaustion archives the whole round, a resumed live fixer reaches `fixedExit` once, and `Call` never re-enters a completed round, so no exit sends twice; an unreadable report logs at Warn as the decision-class notice does.
- The standalone and shuttle-parity geometries leaving `GuardsAccepted` false: a standalone session has no hub gate config, and a call without `--guards` runs under every scoper.
- Hand-over timing: the Bouncer row runs ahead of review and fix in each segment, so it judges round N after fix N and reads round N's fixer-report from disk.
