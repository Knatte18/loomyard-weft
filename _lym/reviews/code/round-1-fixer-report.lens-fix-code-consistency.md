```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers each finding's whole set.

Sets left unchecked:
- F6: I did not re-derive every dropped row or assertion in the diff against the summary's bullets. I checked only the bullets the fix touched.

Findings:
- LOW: `_lym/landing/summary.md`, `## Figures`, last bullet. The new table no longer fits "The tier2 run also runs the tier1 tests, so its count can fall only with tier1's." The fix left this bullet as it was. In the new figures tier1 falls by 606 (7,763 to 7,157) and tier2 by 1,234 (9,515 to 8,281), so more than half of tier2's drop did not come with tier1's.

The other checks agree:
- The restored step names in `landlocally_integration_test.go` and the renamed subtest in `smoke_prebootstrap_integration_test.go` have no stale reference in `internal` or `docs`.
- The new header in `aheadawait_integration_test.go` names a test that exists.
- F7: `driverShuttleConfig` now guards both of its replacements. `smoke_helpers_test.go:181` still replaces `startup_timeout_s` without a guard, but the finding and the fix do not reach it.

Tool calls (no throwaway repository created):
- `grep` over `internal` and `docs` for the renamed step, subtest and test names: my context did not show references elsewhere.
- `grep` over `internal/loomcli` tests for `strings.Replace` on config templates: my context showed only some of the sibling helpers.
