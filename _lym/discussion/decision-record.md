## Goal

```markdown
## Seen

The card gate runs tier0 over the card's own packages only, so a card can pass it while breaking a repository-wide guard.
The batch gate's guard step, or landing, reports the break later, to a fixer without the card's context, sometimes charged to a card that did not cause it.
Neither plan writing nor plan review flagged the conflict (issues #328, #341, #348).

- A card told the implementer to write a test using a name that a repository-wide vocabulary guard rejects in that package.
  The card gate passed and the batch gate failed.
  The fix added a helper that later cards of the plan also had to use.
  (task `fabric-core-pull-replay`, note `01-shed-status-bytes-test.md`)
- A card moved a scratch-directory write to a new file, which broke the uncontained-write guard test in `cmd/lym`.
  That card's gate passed; the next card's gate found the failure.
  (task `fabric-core-add-clone`, notes `11-clone-flow.md`)
- A card added a raw `os.Symlink` call in production code and passed its card gate.
  The agent found it only by running `lym gate test --tier 0 ./cmd/lym` by hand.
  The tier-purity guard in `cmd/lym` is not run by the card gate either.
  `TestFslinkOnly_NoRawLinkCalls` in `cmd/lym/fslinkonly_test.go` is marked `//lym:only parent-align finalize`,
  so a break of that guard is first reported at landing.
  (task `farm-tier-run`, note `weaver-07-farmserve-runs-a1.md`)

## Idea

Run the cheap repository-wide guards in the card gate as well as the batch gate, including guards outside the packages the card touches.
Reconsider why a fast source scan such as the fslink one is landing-only.
Alternatively, or as well, have plan writing and plan review check the names a card prescribes against those guards.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - card-gate-covered-tier-guard-untested (class design, severity MEDIUM, open in rounds 1)
  - implementer-stencil-guard-rule-batch-only (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
