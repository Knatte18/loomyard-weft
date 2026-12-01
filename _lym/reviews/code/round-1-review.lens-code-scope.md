```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the Goal topic that asks for it, and each topic to the changes that build it.

**Decisions.** The answer key is the decision record alone: the board entry's `## Goal`. The record has no `Added after Discussion` entries.

- G1: Plan review checks each card against the overview decisions, the PATTERN files that govern its paths, and what a deleted, emptied or narrowed file or test holds. Plan writing lists every test of a deleted or emptied test file, and review compares that list with the file.
- G2: The plan fix loop stops re-deferring a carried finding the fixer cannot close. The fixer gets a route to the parent, or the loop escalates.
- G3: A mid-round ruling that recasts cards goes back to Plan-Write, or the fixer gets a way to ask for that.
- G4: A test-size or aggregate goal is checked at plan time. Plan review flags one that cannot be reached. A size requirement goes to a plan card, with a stated rule for when a cheaper-tier test replaces a hub test. Or a review finding on an aggregate names its candidates and bar, or becomes a decision.
- G5: A decision that hands a run a hub-wide config write names the hub orch or the operator as the one who applies it. This guidance goes into the discussion write and review steps, the plan write and review steps, and the review guidance.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1 `loom-rubric-plan-review.md`: what a card deletes, empties or narrows, the test-list comparison and narrowed setups (`:135-141`) | G1 |
| C1 `loom-rubric-plan-review.md`: cards against the overview (`:145-147`) | G1 |
| C1 `loom-rubric-plan-review.md`: PATTERN fit widened to the governing entries and their named exceptions (`:163-167`) | G1 |
| C1 `loom-rubric-plan-review.md`: size goal the cards cannot reach (`:148-152`) | G4 |
| C1 `loom-rubric-plan-review.md`: step a task session is refused (`:153-155`) | G5 |
| C2 `loom-block-plan-cards.md`: overview and PATTERN, the test list, narrowed setup (`:100-106`) | G1 |
| C2 `loom-block-plan-cards.md`: aggregate goal in `## Shared Decisions` (`:108-109`) | G4 |
| C3 `loom-template-plan.md`: hub-wide write | G5 |
| C3 `loom-template-plan.md`: aggregate goal checked before the cards are written | G4 |
| C4 `loom-template-discussion.md`, `loom-rubric-discussion-review.md`: hub-wide write | G5 |
| C5 `burler-review-format.md`: hub-wide fix as a `decision` | G5 |
| C5 `burler-review-format.md`: aggregate finding names its bar and candidates, or becomes a `decision` | G4 (issue #360) |
| C6 Bouncer re-deferral escalation: `bouncerstalemate.go` `redeferredCarriedDetail`, `bouncer.go` `settleUndecided`, the `escalationfacts.go` refactor, the `escalation.go` and `doc.go` doc lines, `TestBouncer_CarriedFindingDeferredAgain` | G2 |
| C7 `bouncer-template-escalation.md`, `loom-template-arbiter.md` `stalemate` rule, `orch-role.md` `stalemate` bullet, `docs/overview.md` | Forced by C6 (G2) |
| C8 `burler-step-fix.md`: a deferred reason names what would close the finding (`:60-61`) | G2 |
| C8 `burler-step-fix.md`: parent-ruling case 3, hand back a recasting ruling (`:69-74`, `:78`) | G3 |
| C8 `burler-template-fixer.md`: "the one flag" becomes "the flags" | Forced by G3 |

No change goes without a trace.

**Decisions and the changes that build them**

- G1: C1, C2.
- G2: C6, C7, C8.
- G3: C8, through the "give the fixer a way to ask" alternative.
- G4: C1, C2, C3, C5. The third Idea bullet's "stated rule for when a cheaper tier test replaces a hub test" is built by no change (finding 1).
- G5: C1, C3, C4, C5.

**Findings**

1. LOW, class `scope`. Location: `contracts/stencils/loom/loom-block-plan-cards.md:108-109`.
   - Summary: G4's Idea asks to route a size requirement to a plan card "with a stated rule for when a cheaper tier test replaces a hub test". The diff routes the goal to `## Shared Decisions` with per-card line budgets and the kept tests, but no stencil states when a cheaper-tier test may replace a hub test.
   - Evidence: the board entry's G4 `### Idea` third bullet (`decision-record.md`, the "Test-diff size goal" section). Diff piece 004, `loom-block-plan-cards.md` hunk lines 108-109, and `loom-template-plan.md` hunk lines 211-213 carry no such rule.
   - The Idea section offers its bullets as options, which is why this is LOW rather than higher.

**Considered, not raised**

- C6 applies to every Bouncer perch, Code-Review included, not only the plan loop that G2 names. I raised nothing: one shared Bouncer settles every review loop, and G5's own example is a code-review fixer deferring a finding to the parent, so the same spin in the code loop sits within the entry's intent.
- G3's parent side: `orch-role.md` gives the orch no handling for a fixer's request to go back to Plan-Write. That is a member left out of the affected set, so it belongs to the affected-set lens, not this one.

Tool calls: none. Throwaway repositories created: none.
