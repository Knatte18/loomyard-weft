```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency check: does the change set agree with its sibling cards, rows and cross-references, and was any twin of a changed sentence left as it was?

**MEDIUM — card 11 `queueBackstop`'s `WriteLanding` has no push-skip no-op, while its card 7 twin now does (F8)**
- Changed text: card 7's `landingDeps` sentence now says `WriteLanding` is "a no-op under `pushSkipped`, since a hub with pushes skipped records no landing". Card 9 (leader) says that under `Deps.PushSkipped` the leader "calls no `WriteLedgerLanding`".
- The twin is unchanged: card 11's `queueBackstop` fills `WriteLanding` as `runpusher.RecordLanding` with no push-skip case. On a push-skipped hub, a leader that dies between the move and removing the mark leaves a mark standing. The next `lym fabric anchor` or `pull --hub` would then write ledger landings that the hub's own Finalize path never writes.
- Evidence: `internal/fabriccli/weft_verbs.go` reads the push skip, so fabriccli can see it.

**LOW — the new card 8 (resume-restores-detached) test needs card 4 verbs its Uses no longer lists**
- `TestFinalizeQueue_ResumedDetached` sets up a worktree "detached at a chain commit built with card 3's `BuildLandingChain`, as a leader that died mid-gate leaves it". That setup needs card 4's `CheckoutDetached` and `WriteDetachMarker`.
- Card 8's Uses gained only `Fabric.BuildLandingChain`. The new sentence says the card "needs only card 4's `RestoreDetached` and `ReadDetachState`, card 3's `BuildLandingChain` and card 7's `queueHub`", which leaves out the checkout and the marker write the test uses.

**LOW — card 9's new rule for the leader's own `Held` link disagrees with its own held rule in `takeBatch`**
- Changed text in "Landing the prefix": a `Held` link of the leader's own "sets no outcome … that leader builds no chain and frees the lock as for a needed session".
- The sentence just added to "Taking the batch" in the same card sends a leader "whose synced parent now holds its work" to `landHeld`.
- So a parent that holds the leader's work gets two different paths, depending on whether `parentHoldsWork` or `BuildLandingChain` notices it first. Card 7's `actOnOutcome` "held" bullet ("whatever the entry says") points to `landHeld` for both.

**LOW — two ImpactSummary lines are stale after the edits**
- Card 7's ImpactSummary still lists only the Deps seams and the three `recordLanding` helpers. It doesn't mention the `parentMergeTip` edit, which now changes Parent-Align's locked tip read too (F4).
- Card 4's ImpactSummary doesn't mention the `internal/fabricengine/doc.go` reword now under its Edit list (F12).

Tool calls:
- grep of `internal/fabriccli` for push-skip reads and `acquireBranchLock`. My context had no fabriccli source, which I needed to tell whether the card 11 twin could act on the push skip.
