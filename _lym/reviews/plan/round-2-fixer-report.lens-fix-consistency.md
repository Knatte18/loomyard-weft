```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the fixer's edits still agree with the sibling cards, the overview, the decision record and each other.

1. **LOW** — card 11, the rewritten teardown-cause paragraph ("`cloneSteps` keeps from the facts with today's text and identity: … `adoptRecordedAnchor`'s …").
   It names the engine's lower-case `adoptRecordedAnchor`. Card 11's own Uses list names the core function card 10 creates, `plan:internal/fabriccore#AdoptRecordedAnchor`, so by card 11 the engine name may no longer exist.
   Evidence: card 11 Uses lists `plan:internal/fabriccore#AdoptRecordedAnchor`, and the reviewer's seen-and-not-raised note on card 10 says `AdoptRecordedAnchor` returns `*Refusal`.

2. **LOW** — card 11, the same paragraph ("the error of a failed read or of a stop after the hub's creation, which `cloneSteps` keeps from the facts with today's text and identity").
   Card 11 line 85, which the fix left alone, says a stop is "a stop kind in the facts that `CloneVerdict` maps to today's error". Under that, the facts hold a kind, not an error, before the verdict runs.
   The new text has `cloneSteps` take an error straight from the facts to hand to the teardown, and says nothing of who maps the stop kind to today's error before the teardown runs.
   Evidence: card 11 line 85 against the rewritten line 88 paragraph.

3. **LOW** — card 2, "`TestFabricVerbsRegenerateHubWorkspace` (tier1) is `TestVerbsRegenerateHubWorkspace` moved …" and the other new `internal/ideengine` tests.
   The decision record's acceptance criterion says "every moved cross-module test runs in the package of the module it pins". These tests pin fabric's verbs and regeneration but now live in `internal/ideengine`.
   The parent's added entry "Workspace file assertions live in ideengine tests" authorizes the move. Neither the card nor the change description says that this entry, not the criterion, governs these tests, and a reader checking the criterion would notice.
   Evidence: `_lym/discussion/decision-record.md:381` against `:330`.

Everything else agrees:
- Card 8 no longer describes `addFailAfterWarpHook`, which card 2 now deletes.
- Card 8 points at the moved `AddFailedAfterTheCodeWorktreeStillRegenerates`, and card 2 adds the `commit parent branch record: ` assertion it cites.
- Card 9 names the moved checkout subtests.
- The overview's workspace-builder bullet matches card 2.
- Card 3's Edit and Delete lists match its text.
- `plantTrackedDirt` lives in `livestate_states_test.go`, so deleting `verbs_regenerate_integration_test.go` does not remove it.

Tool calls:
- One grep of the plan cards and the decision record for the renamed or deleted names, plus the definition sites of `plantTrackedDirt`, `primeBranch` and `recordedFileWrite`. My context did not show the cards I had not opened, the acceptance criteria, or which file defines each helper.
