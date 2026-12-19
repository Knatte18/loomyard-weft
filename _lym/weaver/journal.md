## Batch 01-core-leaf, attempt 1

The card gate fails a new top-level test or subtest of internal/webstercore on the count budget until
`lym gate baseline raise github.com/Knatte18/loomyard/internal/webstercore --reason <why>` states why.
This batch raised it for card 1's tests only; a later card that adds tests there should expect the same finding.
internal/webstercore/doc.go holds the package doc, to which each later card adds one paragraph naming its family;
`lym loom lint-comments` requires one sentence per line there.

Reads:
- `internal/webstercore/doc.go`: the core's package doc, where each family paragraph is added
- `internal/webstercore/wayforward.go`: WayForwardSteps, the renderer every core refusal's way forward goes through
- `internal/websterengine/reset.go` lines 87-122: noStartToMoveTo, the wayForwardSteps delegate and resetRefusal

## Batch 02-reset-rules, attempt 1

The reset rules are in internal/webstercore/reset.go; engine refusals are now *webstercore.ResetRefusal errors.
The CLI cut's reset-mode cards can extend that file; its target-name constants are unexported.
The raise of webstercore's count baseline covers TestResetRules only, so a later card adding a top-level test there raises it again.
`lym loom lint-comments` rejects a doc.go sentence broken before "and" when no independent clause follows.

Reads:
- `internal/websterengine/reset.go`: PlanReset and the wrappers that build facts for webstercore's reset rules
- `internal/webstercore/reset.go`: ResetRefusal, the reset facts types and their rules
- `internal/webstercore/reset_test.go`: TestResetRules, the tier0 rule table pattern

## Batch 03-merge-rules, attempt 1

The merge rules are in internal/webstercore/merge.go; gitwrap.go keeps every git read and asks the core what each one means.
The raise of webstercore's count baseline now states TestMergeRules, so a later card adding a top-level test there raises it again.
`lym gate test --tier 1 ./internal/websterengine` passed on the card 3 tree (1377 passed), beyond the tier0-only card gate.

Reads:
- `internal/webstercore/merge.go`: the merge facts types, JudgeParentMerge, StepParentWalk, the head refusal texts and FixCommitVerdict
- `internal/webstercore/merge_test.go`: TestMergeRules, the tier0 rule table of the merge family
- `internal/websterengine/gitwrap.go` lines 40-365: the engine's merge helpers that build facts for the core's merge rules
