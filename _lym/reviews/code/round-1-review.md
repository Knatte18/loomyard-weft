---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:366
    summary: The orch role gives the parent no rule for the fixer's new hand-back of a ruling that recasts the plan; its only rule for a plan under review sends an amending call to Plan-Burler-Review, back into the fix round the hand-back avoids.
    fix: "In contracts/orchrole/orch-role.md, beside the `--amends-plan` paragraph (lines 361-367), add a rule for creel mail from a run's fixer that hands back a ruling recasting the plan: record the ruling as an `--amends-plan` decision naming the cards it recasts, then run `lym loom goto --to Plan-Write` (`--to Parts-Plan-Write` for a split plan) and `lym loom resume`, never `--to Plan-Burler-Review`, so the plan is written again from the record. Unverified: that `lym loom goto --to Plan-Write` is accepted while the plan is still under review rather than settled; the orch role's line 365 states only that a settled plan takes no goto onto its review."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:199
    summary: The new stalemate guidance tells the orch, and the brief's detail tells the arbiter and the orch, to record a decision with `lym loom decision add` before a continue, but the Bouncer serves Code-Review too, where scope is closed and that verb refuses.
    fix: "In the `Cause stalemate` bullet of contracts/orchrole/orch-role.md (lines 195-201), after the new sentence about recording the decision, add the Code-Review route the `Cause decision` bullet (lines 190-193) already gives: at Code-Review, where the scope is closed, rule each re-deferred finding the board entry and the record already ask for in scope with `lym loom circling continue <slug> --in-scope <finding-id>`, and file every other call as a board note before you accept. In internal/shedadapters/bouncerstalemate.go, redeferredCarriedDetail's closing sentence, change `Record the decision each deferral reason asks for, or take the out-of-surface work it names, before a continue.` so it also offers ruling the finding in scope where the task's scope is closed. The test's `strings.Contains` assertion checks only the per-finding part, so it is unaffected."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1581
    summary: "`loom.review.stalemate_rounds` is described as turning the stalemate check off at 0, but the new re-deferral stalemate ignores that setting, and neither the overview nor the `ReviewStalemateRounds` doc says so."
    fix: "In docs/overview.md line 1581, change `0 turns the check off.` to say that 0 turns off the unchanged-rounds check only, and that a carried finding the fixer defers again still escalates as a stalemate. Make the same change to the `ReviewStalemateRounds` doc comment in internal/shedrecipe/recipe.go line 208."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:67
    summary: "The blast radius `review` names less than the diff can break: the diff also changes the discussion writer's and plan writer's stencils and the plan-cards block, which are writing steps, not review."
    fix: "In _lym/landing/summary.md, `## Merge danger`, change the `**Blast radius:**` line's word from `review` to `loom`, which covers the loom's writing and review steps. Keep the line to that one word, and run `lym loom validate-description` after the edit."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shedadapters/bouncer_stalemate_test.go:300
    summary: A BLOCKING finding counts as gating in redeferredCarriedDetail, but every escalating row of TestBouncer_CarriedFindingDeferredAgain uses MEDIUM, so dropping BLOCKING from the condition fails no test.
    fix: "Add a row to TestBouncer_CarriedFindingDeferredAgain named `BlockingCarriedFindingDeferredInBothRoundsEscalates`, with `firstReport: deferringFixerReport`, `secondSeverity: \"BLOCKING\"`, `carries: \"F1\"` and `want: shedengine.Awaiting`. The existing brief assertion then checks its detail too."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shedadapters/bouncer_stalemate_test.go:300
    summary: redeferredCarriedDetail's documented failure path, where a review of either round does not read and the round settles as it would without the check, has no test row.
    fix: "Add a row to TestBouncer_CarriedFindingDeferredAgain whose round-1 review at roundReviewPath(h.cfg.RunDir, 1) is overwritten with unparseable content, for example through a new per-row field the loop applies after newStalemateHarness. Write round 1's fixer report again after that overwrite, so the report stays newer than the review and the parse error, not the age rule, is what the row reaches. Use the carried MEDIUM finding deferred in round 2, and want `shedengine.Stuck` with no escalation record. Unverified: that the harness's round-1 fixer-report path is roundFixerReportPath(h.cfg.RunDir, 1)."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shedadapters/doc.go:172
    summary: The doc line `The round before had deferred that finding too, since another fix round would only defer it again.` puts the cause on the wrong clause; the earlier deferral is not caused by what another round would do.
    fix: "In internal/shedadapters/doc.go, replace lines 171-172 with: `A stalemate is also a round below the soft-cap window whose fixer deferred a MEDIUM or BLOCKING carried finding that the round before had deferred too.` followed by `Another fix round would only defer it again, so the round escalates.`"
---

# Code-Review round 1

The diff makes every change the Goal asks for, with one route per topic:

- plan review checks cards against overview decisions, the PATTERN entries governing their paths and the contents of what they delete or narrow;
- plan writing lists a deleted test file's tests;
- the Bouncer escalates a carried finding the fixer defers again;
- the fixer hands back a recasting ruling;
- aggregate goals are checked at plan time and raised as decisions in review;
- hub-wide config writes go to the hub orch or the operator.

The Go change is correct on every path the correctness lens ran:

- carried-finding identity goes through the previous round's ids;
- the first round returns early;
- a finding fixed before, a new finding, a LOW finding and the soft-cap window do not escalate;
- a replay re-reads the recorded stalemate through `stalemated`.

The findings are about the parent side the new routes lead into, and about test coverage.

### [MEDIUM] The orch has no rule for a fixer's hand-back to Plan-Write

**Location:** `contracts/orchrole/orch-role.md:366`

**Issue:** `burler-step-fix.md`'s new case 3 has the fixer leave a recasting ruling undone and ask its parent for the run to go back to Plan-Write.
The orch role, the parent's instructions, has no rule for that mail.
For a plan still under review, its only rule for an amending design call is `--amends-plan` plus `lym loom goto --to Plan-Burler-Review` (lines 361-363).
That sends the recasting back into a burler fix round, the spin issue #331 asks to stop.
The Plan-Write route at line 366 is stated only for a settled plan.

### [MEDIUM] The stalemate route names a verb Code-Review refuses

**Location:** `contracts/orchrole/orch-role.md:199`

**Issue:** The Bouncer settles every review perch, so the new re-deferral stalemate fires in Code-Review too.
The orch role's new sentence and the brief detail rendered by `redeferredCarriedDetail` both ask for `lym loom decision add` before a continue.
From the first Code-Review round that verb refuses (`orch-role.md:169-170`).
The `decision` cause's bullet gives the in-scope route for that case; the stalemate bullet does not.

### [LOW] `stalemate_rounds` 0 no longer turns every stalemate off

**Location:** `docs/overview.md:1581`

**Issue:** The overview and `ReviewStalemateRounds`'s doc say 0 turns the check off.
The new re-deferral check runs whatever that setting is (`doc.go`: "That check needs no seam"), so an operator reading either text expects no stalemate escalation at 0.

### [LOW] The blast radius names less than the diff changes

**Location:** `_lym/landing/summary.md:67`

**Issue:** The diff changes the discussion template, the plan template and the plan-cards block, which steer the loom's writing steps, besides the review stencils and the Bouncer.
`review` names only the review side.

### [LOW] The BLOCKING half of the gating condition is untested

**Location:** `internal/shedadapters/bouncer_stalemate_test.go:300`

**Issue:** `gating` accepts BLOCKING or MEDIUM, and only MEDIUM rows escalate in the new test.

### [LOW] The unreadable-review path of the new check is untested

**Location:** `internal/shedadapters/bouncer_stalemate_test.go:300`

**Issue:** The doc comment promises that a review of either round that does not read leaves the round to settle as before.
No row lays out such a review.

### [NIT] A causal clause on the wrong sentence in `doc.go`

**Location:** `internal/shedadapters/doc.go:172`

**Issue:** "The round before had deferred that finding too, since another fix round would only defer it again" reads as if the earlier deferral were caused by the next round.
The reason belongs to the escalation.

## Rejected

- No stated rule for when a cheaper-tier test replaces a hub test (lens:code-scope).
  The Goal's `### Idea` bullets are options, and the diff takes the others: a plan-time check with per-card budgets and kept tests, a plan-review finding for an unreachable goal, and a review format that turns an unmet aggregate into a `decision`.
  The problem the entry describes, a size goal surfacing first in a code fix round, is covered without it.
