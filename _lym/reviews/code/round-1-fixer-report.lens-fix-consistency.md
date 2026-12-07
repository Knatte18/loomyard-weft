```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4, F6 and F7 change set against its siblings.

1. **LOW**: `_lym/landing/summary.md`, `## Tests`, the `TestDeriveChanges` bullet.
   - The fix added the `${configDir}` whole-run case to the summary's fallback bullet, but the Tests bullet's "runs whole for …" list still ends at "a tier config extending a package".
   - It also omits the shared-base `extends` list row and the new `TestDeriveDiff_TreeSettingTurnsANarrowingDiffWhole`.
   - The `TestReader_Imports` and `TestReader_TestSide` sentence is general enough to stand.
   - Evidence: the summary text as read before the edits; none of the three summary edits touched `## Tests`.

I found no other disagreement. `doc.go`, the `specifiers`, `readTemplate`, `readChain` and token-kind comments, the `extending` initialisation in `newReader` and the `docs/overview.md` entries agree with the changed code.

Tool calls:
- One grep over `docs`, `gatecli`, `langtable`, `importimpact` and `typescriptimpact` for sibling descriptions of the changed behaviour; my context did not hold those docs. Its output was truncated to a preview, which showed the two `docs/overview.md` typescript entries. I did not read the rest, so `gatecli` and `docs/languages.md` are not verified.

I created no throwaway repositories.
