```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking each sentence added to card 15 against the code at HEAD.

**No findings.** Every added sentence holds against `validate_test.go` as read in this session:

- **Reparse subtest:** it pins no check ID and asserts that `Reparse().Part` is the receiver's scope.
- **`ValidateFormat`:** `TestValidate_FormatAndApproval` asserts that it never reports `plan-unapproved`.
- **`Ref`:** the four checks named are the ones whose cases assert it.
- **`Detail`:** each listed string, including the absence cases (`background` and the `spell it as` remedy), matches an assertion in the file. The list leaves out no `Detail` assertion I see there.
- **"Own row" sentence:** it is consistent with the following "get no row" sentence.

Outside my lens: `TestValidate_RootFilenameCanonicalizesEndToEnd` also asserts the parsed `Targets` (`LICENSE#`, `Makefile#`), which is neither a count, a `Ref` nor a `Detail`. `normalize_test.go` appears to cover that canonicalization.

I made no tool calls, so there are no per-call lines and no throwaway repository.
