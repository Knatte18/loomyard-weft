```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything outside the changed lines that the diff's changes force.

**Per change, the set found:**

- **New re-deferral stalemate in `settleUndecided` (`redeferredCarriedDetail`), cause `stalemate` reused.**
  - `bouncer-template-escalation.md:21`: covered.
  - `loom-template-arbiter.md:118`: covered.
  - `orch-role.md:195`: covered for plan perches, not for Code-Review (F2).
  - `docs/overview.md:1372`: covered.
  - `docs/overview.md:1580-1581`, the `loom.review.stalemate_rounds` description: not covered (F3).
  - `internal/shedrecipe/recipe.go:207-208`, the `ReviewStalemateRounds` doc: not covered (F3).
  - `escalation.go` `EscalationCause` doc and `doc.go`: covered.
  - `stalemated`, which reads the recorded stalemate on replay: covered by the existing branch.
- **`deferredBlockingFindings` refactored onto `deferredReviewFindings`.** The signature is unchanged, so callers in `escalationfacts.go` are unaffected: covered.
- **Fixer parent ruling rule gains case 3, a hand-back to the writing step.**
  - `burler-template-fixer.md:58`, now "the flags": covered.
  - `internal/burlerengine/prompt.go:276-278` refers to the rule generically: covered.
  - `orch-role.md`, the parent side that receives the hand-back: not covered (F1).
- **Deferral reason must name what closes it; a carried finding goes to the parent.** Fix step and template are consistent: covered.
- **Hub-wide config write guidance.** Discussion template, discussion rubric, plan template, plan rubric and review format: covered.
- **Aggregate goal guidance.** Plan-cards block, plan template, plan rubric and review format: covered.
- **PATTERN.** No declared changes, so nothing to land. No PATTERN entry is touched by the stencil or Go changes: covered.
- **Commit messages.** All three commits' claims match the diff, and the `Root-Cause:` trailer names the defect at `settleUndecided`: covered.

**Findings:**

- **F1 — MEDIUM, consistency.** Location: `contracts/orchrole/orch-role.md:361-367`. The orch role has no rule for the fixer's new hand-back mail asking to send the run back to Plan-Write. For a plan still under review, its only rule for a design call that amends the plan is `--amends-plan` plus `lym loom goto --to Plan-Burler-Review`. That sends the recasting back into a burler fix round, which is the spin the Goal's issue #331 topic asks to stop. Its Plan-Write route (line 366) applies only to a settled plan. Evidence: `orch-role.md:361-367`; `burler-step-fix.md`, new case 3 (diff lines 69-74); `orch-role.md:326-328`, which covers only mail that expects a reply.
- **F2 — MEDIUM, consistency.** Location: `contracts/orchrole/orch-role.md:199-200` and `internal/shedadapters/bouncerstalemate.go:397-399`. The Bouncer serves Code-Review perches too, so the new stalemate fires there. At that point `lym loom decision add` refuses: scope is closed (`orch-role.md:169-170`).
  - The new stalemate bullet and the brief detail ("Record the decision each deferral reason asks for … before a continue") offer only `decision add`.
  - Unlike the `decision` bullet (`orch-role.md:190-193`), they give no `lym loom circling continue --in-scope <finding-id>` route for Code-Review.
- **F3 — LOW, consistency.** Location: `docs/overview.md:1580-1581` and `internal/shedrecipe/recipe.go:208`.
  - Both say `loom.review.stalemate_rounds` 0 "turns the check off".
  - The new re-deferral stalemate ignores that setting (`doc.go`: "That check needs no seam"), and neither text says so.
  - An operator who sets 0 to turn stalemates off still gets `stalemate` escalations.

Tool calls:
1. Grepped contracts, docs and plugins for `stalemate` and for the fixer's flag wording, to find describers outside the diff that the manifest lacked.
2. Read `docs/overview.md:1578-1582`, the orch role's lines mentioning the fixer, and the files referring to the parent ruling rule, to check the config description and the orch's handling of fixer mail.
3. Read `orch-role.md:322-335` and the ruling references in `prompt.go`, to see how the orch treats agent mail without `--expect-reply`.

I created no throwaway repositories.
