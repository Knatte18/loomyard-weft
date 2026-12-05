```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1–F5 change set. I found two stale twins.

**[LOW] `internal/gatecli/scope.go:95-96`, the `editedTiers` field comment**
- It still says the tiers are those "whose test files the change edits in a package of the scope".
- The fix changed the selection to the tiers of a package's test files where the change edits any `_test.go` file. Compare `doc.go` and the `withEditedTiers` doc.
- Evidence: `scope.go:96` kept the old wording, while `scope.go:89` and `scope.go:485` were updated in the same commit.

**[LOW] `internal/gatecli/scope.go:204`, the `computeScope` doc**
- It says "each higher tier whose test files the change edits in one of those packages". It states the old per-file rule.
- A support-file-only edit now selects the package's tier1 tests, which the line contradicts.
- The reviewer's F4 fix text for `loom-plan-spec.md:341` used the same phrase, and that spec sentence carries the same staleness.
- `contracts/specs/loom-plan-spec.md:341` is a twin of the same wording. F4 asked for that exact sentence, so it is reviewer-proposed, but it no longer matches `doc.go`.

**[LOW] The stderr line**
- It is emitted at `cardtiers.go:159`. The text is "the change edits tier1 tests in a, so tier1 runs over those packages too". It is now inaccurate when only a support or tier0 test file was edited.
- It is pinned in `cardtiers_test.go:73`, `cardtiers_test.go:94`, and `scopes_integration_test.go:1058`. Those pins only cover cases where a tier-N test file was edited, so they still pass.
- This is a minor wording drift, not a behaviour fault.

No other stale twins: `doc.go` (lines 74 and 305-320), `tiers.go:93`, and the `PATTERN-test-speed.md` row agree with the new rule.

Throwaway repositories created: none.

Tool calls:
1. `grep` across `*.go` and `*.md` for the old "edited test file" phrasings, because my context lacked the other files that carry the wording.
2. `sed` of `scope.go:198-210` and the integration-test spans at 1050-1060 and 1594-1603, because my context lacked the `computeScope` doc and those two stderr and record assertions.
