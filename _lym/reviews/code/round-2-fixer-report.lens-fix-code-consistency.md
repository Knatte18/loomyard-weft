```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: checking that the change set agrees with its surroundings and covers the full set each finding names.

Every finding's set was checked; none left unchecked.

no findings

- F1's set has five scenarios, and each one is now a flow step:
  - the dropped landing under a newer one, together with the removed pair that is not recorded again;
  - the dropped run owned elsewhere;
  - the beam's dropped-landing refusal with `lym fabric push`;
  - the `SettleRefused` origin-only hand-over.

  In summary.md, the "What changes" list and the Design decisions list both match these steps. The test's doc comment matches them too. The three scenarios still dropped are `ALandingCommitRemovedFromTheParent…`, `ABeamParentIsHeldBackWhole…` and `AnOlderTipIsPushedWhileANewerRunOwnedElsewhere…`, and each is a row in `TestDecideParentPush`. So the claim that it pins all three holds.
- F2's set covers the stale measurement lines. No `.go` or `.md` file outside the reviews still holds `fa47543c2` or "run alone on this machine". The step names the fix replaced (`ALandedBeamRunTakenOverOnOriginAloneIsHandedOver`, `ABeamMembersLandingIsPushedThroughTheBeamsOwnTarget`) are not referred to anywhere else either.

Throwaway repositories created: none.

Tool calls:
- grep across the repo's `.go` and `.md` files for the replaced step names and the old measurement wording. My context held only the files the fixer read, not every doc that might refer to them.
- grep of `parent_decide_test.go` for its case names, to check the summary's claim that the decide test pins all three dropped scenarios. My context had seen only that file's lines mentioning "dropped".
