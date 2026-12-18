## Goal

```markdown
## Seen

In run lymnet-farm-layer, two cleanupcli tests failed at the landing gate.
The cleanup verb's temp segment sweeps the shared `/tmp/lym-1000` root,
and it could not remove `/tmp/lym-1000/r24hl/TestAnOwnUserRunnerTakesRunsOverThePeerLink…/010/lym/farm-own-user/stores/neve`,
owned by sub-uid 100000 with mode 0700.
A killed run of that farm test left it, since its `t.Cleanup` never ran.
Until the tree is removed with `unshare --map-auto --map-root-user rm -rf`, every `lym cleanup --apply` on the machine fails on it.

## Idea

The cleanup verb's temp sweep removes a dead run's sub-uid tree itself, through the same user namespace mapping the test used,
or the own-user farm test creates its store so that the user who owns `/tmp/lym-<uid>` can remove it.
Cleanup tests never depend on what other runs left in the shared temp root.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-two-way (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
