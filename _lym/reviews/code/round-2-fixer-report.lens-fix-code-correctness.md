```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens on the F24 and F25 changes (F26 is a doc edit).

No findings.

- **F24:** `LandKey` is an untyped string constant, so it works as a map key in the `Categories` literal. The `yaml:"land"` tag is unchanged, and the alignment is consistent. In `samplerSettingLookup`, `key == samplerengine.LandKey` compares the same value as before. Other `"land"` literals in the repo are tests, or a different `"land"` (`reportengine.PhaseLand`), so no caller changes.
- **F25:** Dropping `TestStanding_Stands` leaves `errors`, `context` and `tiergate` still used in `head_test.go`, in `scriptedHeads` and the other tests. `vet` and the build passed.
- **F25 rows over `h`:**
  - `(hanf/login, 2)`: the origin read finds the branch, so Stands returns true.
  - `(feature/absent, 0)`: the branch is absent and no pull request is named, so false.
  - `(feature/absent, 1)`: the scripted head is open, so true.
  - `(feature/absent, 2)` and `(feature/absent, 3)`: closed and merged, so false.
  - `(feature/absent, 4)`: `scriptedHeads` has no entry and returns "not found", so Stands returns false and an error.
- **Unreadable origin:** The unreadable-origin check passed in the tier1 run of `TestFile`, so the real origin read errors for a missing path. If `Stands` swallowed the error, `got || err == nil` would fail.
- **Red-check:** The fixer broke `stands.go` (`StateOpen` → `!= StateMerged`). The tier1 run failed the closed row `(feature/absent, 2)` and the `(feature/absent, 4)` row, so the moved rows do guard `Stands`. The fixer restored the line, and `git diff` was empty afterwards.

I made no tool calls and created no throwaway repositories.
