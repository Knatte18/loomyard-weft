```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F24, F25 and F26 change set for consistency with its surroundings and the sets those findings name.

No findings.

Sets unchecked: none.

- **F24 (every `"land"` key literal):** the earlier repo-wide grep for `"land"` found only `config.go` and `samplerwiring.go` in non-test code. Both now use `LandKey`. The remaining hits are test literals, the `yaml:"land"` tag and unrelated `"land"` strings, and none of them is the key's second copy.
- **F25 (hand-written `Standing.OnOrigin` answers):** the grep for `OnOrigin:`, `reviewtask.Standing{` and `TestStanding_Stands` found no other `reviewtask.Standing` literal and no leftover reference to the deleted test. The other `OnOrigin` hits are other modules' own seams, outside this finding's set. `scriptedHeads` stays in `head_test.go` and `file_integration_test.go` still uses it. The header of `head_test.go` was updated to match.
- **F26:** `validate-description` passed.

Calls made:
1. `grep` for `OnOrigin:`, `reviewtask.Standing{` and `TestStanding_Stands` across the repo's `.go` and `.md` files: the context held no search for other hand-written `Standing` literals or references to the deleted test.

I created no throwaway repository.
