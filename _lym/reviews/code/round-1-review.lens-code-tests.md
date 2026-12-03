```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **Worktree `beam.yaml` rename.** An older build's `default` becomes `auto`, and a number from 1 to 26 becomes its letter, in both `beam.account` and `beam.task_account`. Every other key is kept.
   - Pinned by `TestRenameWorktreeValues`, in its new rows at `internal/dobbyengine/reinterpret_test.go:256-284`.
   - Also pinned by `TestEnsure_RenamesLegacyAccountValuesToListedLetters`, at `internal/hubreconcile/accountletters_integration_test.go:225-236`, for the prime and pair-a.
2. **Entry `account` rename, including an entry with no `run_settings`.**
   - Pinned by the integration test: the `only-account` entry becomes `B` and `with-settings` becomes `auto`, at `accountletters_integration_test.go:222-224`.
   - Also pinned by `TestRenameEntryAccount`, at `internal/dobbyengine/accountrename_test.go:129-136`.
3. **A number above 26 stays.**
   - Pinned by the `TestRenameWorktreeValues` row at `reinterpret_test.go:280-284`.
   - Also pinned by the `TestRenameEntryAccount` row at `accountrename_test.go:133`.
4. **The hub-wide step adds a missing letter in a commit made before a worktree's rename to that letter.**
   - Pinned by the integration test. The `beforeCommit` hook reads `HEAD:claude.yaml` on the board when the prime commits and asserts `[A B C]`, at `accountletters_integration_test.go:207-221`.
5. **A held rename waits when the hub-wide step is skipped, and the stamp stays stale.**
   - Pinned by the integration test's first walk: entries unchanged, prime `account: 3` kept, no stamp, at `accountletters_integration_test.go:189-203`.
   - The rule that a held worktree alone marks the walk skipped is not pinned on its own, because the hub-wide skip also leaves the stamp stale there. A break would only delay the rename while the legacy value keeps loading, so this is not critical. No finding.
6. **No machine file is touched.**
   - Pinned at `accountletters_integration_test.go:242-244`.
7. **The widened list keeps the file's other content.** It goes through `configengine.Set` → `setSparse`, which existing configengine set tests already cover. Not new behaviour of this diff.
8. **A failed hub-wide commit restores the widened list.** `claude.yaml` sits in the config dir that `snapshotConfig` covers, and the existing `EnsureFailingAfterHubWideWrite` path pins the restore. Covered.
9. **The entry carry keeps an entry's `run_settings` while it renames its `account` in the same write.** None. See F1.

**Findings**

- **F1 — MEDIUM, class `design`**
  - Location: `internal/hubreconcile/accountletters_integration_test.go:222-224`.
  - Summary: no test catches the account rename dropping or altering the `run_settings` of an entry it rewrites. That break would lose board data.
  - Evidence:
    - `RewriteEntrySettings` now writes back `entry.RunSettings = rewritten.RunSettings` for every entry with a change line, at `internal/boardengine/runsettings.go:69-70`.
    - In `carryMovedRunSettings`, an entry whose only change is its account takes that path. Its `run_settings` pass through untouched, at `internal/hubreconcile/walk.go:499-516`.
    - The integration test's `with-settings` entry (`"run_settings":{"drift":{"scope":"full"}}`, test line 175) is exactly this case. But `boardAccounts` decodes only `slug` and `account` (test lines 131-136), so a rewrite that lost `drift.scope` would pass.
  - Fix: assert in the existing integration test that `with-settings` still holds `run_settings` `{"drift":{"scope":"full"}}` after the second walk. This adds an assertion, not a new test.

- **F2 — LOW, class `consistency`**
  - Location: `internal/hubreconcile/seam_enforcement_test.go:279-287` (diff lines).
  - Summary: the diff widens the import allowlist of a test that exists at the review base, adding `internal/beamsetting` and `internal/yamlengine`.
  - Evidence: no commit in the range carries a `Loosened-Check:` trailer (`git log` output in context). The rubric's "Loosened checks" bullet calls a widened limit a finding without one.
  - The widening is forced by the new `configengine.Set` call, which needs `yamlengine.KV`, and by the `beamsetting` constants in `accountletters.go:17-22`. The handler should weigh whether an import allowlist counts as a "limit" under that bullet.

**No redundancy finding**

- `TestRenameEntryAccount` is a cheap tier-0 table over a separate exported surface, the entry field. `TestRenameWorktreeValues` drives the `beam.yaml` file instead, so neither covers the other's surface.
- Its expected values are literals, not tautological.
- The `TestRenameWorktreeValues` rows are rows in the existing test, not new tests.
- The tier-1 integration test is the one the acceptance criterion asks for.

Tool calls: none. No throwaway repository was created.
