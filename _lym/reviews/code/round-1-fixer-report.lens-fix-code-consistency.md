```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

Sets left unchecked: none for F4, F5 and F6. F3 was checked only for a sample of Finalize's refusal strings, comparing the base tests with the current ones, not for every refusal. F1 and F2 rest on single cases, not sets.

1. **LOW** — `_lym/landing/summary.md`, the three new `TestFinalize_StuckReasons` rows against the "Design decisions" bullets.
   - The first bullet still says "A narrow test or row stays only when it alone guards one of five mistakes".
   - A missing parent pair, a failed records commit and a failed sandbox reap are none of the five (lost work, landing without gate or review, wrong push, removal of a pair in use, wrong record).
   - These rows stand on the second bullet, "A refusal is tested once for each verb that must make it", so the word "only" in the first is now wrong.
   - The F3 table cell's "a refusal tested once for its verb" in the "Guards" column shows the same mismatch.

2. **LOW** — `docs/research/no-fake-other-modules/loom-landing.md`, line 97, the resolver row the F6 fix edited.
   - `countingResolver` is also used in `internal/landingshed/verifygate_integration_test.go` (`grep -lw`).
   - None of the row's file entries matches that file: `landing_fixture_test.go`, `finalize_*_test.go`, `autorun_test.go`, `premerge_test.go`, `locallanding_rules_test.go`, `guardedrows_test.go`.

Outside this change set: line 103 of the same doc still names `parentalign_test.go`. The change did not edit that row, and F6 said to leave such rows.

No other disagreements found:
- **F4:** the other transient-class assertions in the package are exact or assert that there is no mark.
- **F5:** no use of the three removed names was left in `docs` or `internal`.
- **F6:** the changed rows name no missing stand-in.

Tool calls (each read something my context did not hold):
1. `git diff` of `loom-landing.md` against the base, to see which rows the change edited.
2. `grep` for `TransientOf` in the package tests and the removed lines, to check F4's sibling assertions.
3. A loop looking for unused names in `landing_fixture_test.go`, to check F5's set; it printed nothing and exited 1, so I don't count it as proof.
4. `grep` for the resolver and world stand-in types and the files using them, to check F6's rows.
5. A count of refusal strings in the tests, base against now, to check F3's set.
6. `git grep` in the base tests for "has uncommitted changes", to explain a count that dropped; the flow's "before the merge-in" assertion still covers it.

No throwaway repository was created.
