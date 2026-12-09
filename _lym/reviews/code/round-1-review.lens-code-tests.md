```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A conflicting merge files the task with the perch on, using the hub's budget, at least one round, and a hard cap above it.** Without this, a conflict resolution would land unreviewed. Pinned by the `TestMergeParent` rows `ConflictTurnsAnOffPerchOnForOneRound` and `ConflictKeepsTheHubBudget` (`internal/beamcli/mergeparent_test.go`, diff lines 208–219). They check the exact `max_bounces` and `hard_max_bounces` values, and the shared assertion that `run_settings` load as a loom document through `configreg.PrepareRunSettings`.
2. **A clean merge files the task with the perch off.** Run settings of `{max_bounces: 0}` with no hard cap must still pass as a loom document at Seed-Child. Pinned by the `CleanMergeTurnsThePerchOffWhateverTheHubBudget` row, plus the clean-path rows `DoneMergeTaskTakesTheNextNumber`, `CompletedRunAndLeftoverBranchSkipped` and the long-slug row. The `PrepareRunSettings` and `reflect.DeepEqual(loom["code"], tt.wantCode)` assertion covers it (diff lines 253–269). Setting the hub's caps to 3/5 in the clean row means a regression that leaks the hub budget into a clean merge would fail.
3. **The conflict signal is a real trial merge.** A beam only behind its parent, or with clean changes, reads as no conflict, and a beam whose side conflicts reads as a conflict. Pinned by `internal/beamcli/deps_integration_test.go:146` (a parent commit on a file the beam leaves alone gives false) and `:172` (both sides wrote `shared.txt` apart gives true). Those tests predate the diff but cover the seam the diff now relies on. No test pins the "beam only behind" case separately. A beam with no commits of its own gives a clean `MergeTree` for the same reason as `:146`, so I raise no finding.
4. **The perch's instructions appear in the task body only when the perch runs.** Pinned by the body assertion `strings.Contains(body, "reviews the merge alone") != reviewed` (diff line 281), which runs on every filing row in both directions.
5. **The result's `code_review` key matches the filed budget.** Pinned by `got["code_review"] != reviewed` (diff line 286) on every filing row.
6. **A failed conflict read is refused, nothing is filed, and the refusal names the way forward.** This is a single refusal, not a critical behaviour. It is covered anyway by `UnreadableConflictRefused` (diff lines 197–201), whose substrings match `rerunRefusal`'s wording (`internal/beamcli/pr.go:285`).

**Findings**

None. The diff adds rows to the existing table-driven `TestMergeParent` rather than new tests, so no narrow test could be merged into a broader one. No row duplicates another: the clean row with caps 3/5 differs from the clean rows on default caps by the hub budget it ignores, and the two conflict rows test the two sides of `max(caps.Soft, mergeParentMinRounds)`. No assertion is loosened. The removed fixed-struct caps check became an exact `DeepEqual` on the whole `code` map, which is at least as strict. The old `HubBudgetKept` 3/5 expectation now lives in `ConflictKeepsTheHubBudget`, and the old off-perch-to-one-round case in `ConflictTurnsAnOffPerchOnForOneRound`.

Tool calls: none, and no throwaway repositories were created.
