```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test row that would fail if it broke, and flag any behaviour no row pins.

**Behaviour → test that pins it**

1. `LoadConfig` skips a per-task value whose winning layer is the default file: `TestLoadConfig`, row "a per-task value the default layer alone holds loads unchecked" (config_test.go:44).
2. `LoadConfig` still refuses a value from a higher layer when the default file holds one too: `TestLoadConfig`, row "a refused value the default layer holds is still refused once the worktree layer holds one" (config_test.go:45).
3. `MoveLine(primeFile)` names the prime's file for a moved or refused setting: `TestMoveHubDefaultsToPrime` checks every line where `Refused || Moves()` holds (hubdefaults_test.go:268).
4. The "moved … default file keeps it until the prime's upstream branch holds the move" line: `TestMoveHubDefaultsToPrime`, row "with an upstream, a moved key stays in the hub file until the upstream sets it" (hubdefaults_test.go:213). The integration mail check also pins it (ensure_integration_test.go:229).
5. `MarkPublished` with no upstream, where a moved key or one the prime sets leaves in the same walk: the pre-existing `TestMoveHubDefaultsToPrime` rows, which have `hasUpstream` false and a `wantHub` without the key.
6. `MarkPublished` with an upstream that lacks the key keeps it, both for a moved key and for one the prime sets: rows at hubdefaults_test.go:213 and :222.
7. `MarkPublished` with an upstream that sets the key drops it: row at hubdefaults_test.go:232.
8. `MarkPublished` refuses an upstream file that does not parse with `ErrInvalid`: `TestHubDefaultSettings_RefusesAFileThatDoesNotParse`, row "the prime's file at its upstream branch" (hubdefaults_test.go:286).
9. `RecordsFileAtUpstream` reports no file at the tip, then reads the file once it is there: `TestEnsure_KeepsAMovedBeamSettingInTheBoardUntilThePrimesUpstreamHoldsIt`, through its first and second walks (ensure_integration_test.go:199). It has no direct unit test.
10. `RecordsFileAtUpstream` returns an error on a failed ref or blob read, and the walk fails: **none**.
11. `moveBeamDefaultsToPrime` sets deferred while a setting waits, so the stamp stays stale: the integration test above (ensure_integration_test.go:225).
12. A later walk drops the key once the upstream holds it, with no second move commit and the stamp written: the same integration test (ensure_integration_test.go:239–247).
13. `Reported()` keeps a waiting setting the prime already sets out of the notice, so it is not mailed again on each walk: **none**.
14. `RenameWorktreeValues` rewrites each renamed value and keeps the other keys, ordered across both lists: `TestRenameWorktreeValues`, row "each renamed value is rewritten and every other key kept" (reinterpret_test.go:415).
15. `RenameWorktreeValues` renames `merge` to `trail`: row "a renamed merge becomes trail".
16. `RenameWorktreeValues` leaves an already-migrated file as it is: row "a file with no renamed value is left as it is".
17. `RenameWorktreeValues` leaves an absent file absent: row "an absent file stays absent".
18. `reconcileWorktree` runs the rename for the prime and for a pair, commits the file, and mails a line naming it: `TestEnsure_RenamesRetiredBeamValuesInEveryWorktreesOwnFile` (ensure_integration_test.go:151). `assertClean` and the mail-line check cover it.
19. `reconcileWorktree` restores config and returns a `WorktreeError` naming the beam file when the rename fails: **none**.
20. `RenameRunSettingsValues` now reads `renamedValues()`: a pure refactor, covered by the existing run_settings rename tests.
21. The `notifyMovedKeys` wording change: the integration mail checks match by substring, and the existing assertion at ensure_integration_test.go:1360 still matches, since the old phrase is a prefix of the new one.

The two tests repaired in 6ea75f966 are both new in this range, so nothing at the review base was loosened. The `[4]string` change replaces a wrong expected literal with a literal that matches `retiredMeaning` for `on`. The second test now pushes to a second remote of the same bare repository, so its first-walk and second-walk assertions are intact. The expected values in the new tests are independent: they are literals plus the `configengine.ConfigFile` path helper, never the code under test.

**Findings**

- **MEDIUM**, class design, location `internal/dobbyengine/hubdefaults.go:81` (`Reported`) and `internal/hubreconcile/beamdefaults.go:130` (`moveLines`).
  - Summary: the suppression of a waiting setting the prime already sets ("a setting that waits is not mailed again", which the change description states as a design decision) has no test that fails if it breaks.
  - Evidence: `TestMoveHubDefaultsToPrime`'s row "with an upstream, a key the prime sets stays in the hub file until the upstream sets it" (hubdefaults_test.go:222–230) has no `wantLines`, and the loop only checks that wanted texts are present (hubdefaults_test.go:262–278). Making `Reported()` always return true passes every row.
  - The integration test's second walk (ensure_integration_test.go:234–247) does not inspect the mail either.
  - Fix: on that row, assert that the reported lines are empty, or that no line holds `beam.pull_request`.
- **LOW**, class design, location `internal/hubreconcile/walk.go:406–409`.
  - Summary: no test covers the failure path of the new rename step in `reconcileWorktree`, where a failing `RenameWorktreeValues` restores the snapshot and returns a `WorktreeError` naming the worktree's beam.yaml.
  - Evidence: no test in `internal/hubreconcile` drives an error out of `RenameWorktreeValues`. A `layerValues` parse error would already fail `configsync.ReconcileAll` first, so only a `configengine.Set` failure reaches this path.
- **LOW**, class design, location `internal/fabricengine/committedfile.go:54–67` and `internal/hubreconcile/beamdefaults.go:72–75`.
  - Summary: nothing pins the error path of `RecordsFileAtUpstream`, where a non-`ErrPathNotAtRevision` read failure or an `upstreamSHAAt` failure fails the walk with the file named.
  - Its found and not-found paths are covered only through the tier-1 Ensure test.
  - Evidence: grepping the `_test.go` files for `RecordsFileAtUpstream` finds no match.

**Tool calls**

1. Grepped the test files for `RecordsFileAtUpstream`, `Reported()`, `Waits()`, `MarkPublished` and the notice text, and read `commitBoardBeamSettings` and `boardBeamSettings`. My context lacked which tests reference the changed symbols and what the upstream fixture commits.

I created no throwaway repository.
