```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I traced each behaviour the diff adds to the test that would fail if it broke, and checked for narrow tests and loosened assertions.

**Per critical behaviour, the test that pins it**

1. **Request pointer renders only while its mail can reach the orch.** Pinned by `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` (internal/orchengine/prompt_test.go:406). It is guidance text; a break lands no wrong code and corrupts no record, so it is not critical.
2. **Nil `Paths.Requests` renders every pointer.** Pinned by `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`, through its new role-names-every-file assertion (prompt_test.go:397).
3. **`role-autonomy.md` holds the orch's own level's column.** Only the header is pinned (prompt_test.go:452). The body is pinned by `TestRenderActionsAt` (internal/stopclass/stopclass_test.go:632).
4. **`role-autonomy-levels.md` holds the whole table.** Only the header line is pinned (prompt_test.go:459). No test pins the body. Before this diff an assertion checked that the file carried all of `AutonomyTable()`; see finding 1.
5. **`RenderActionsAt` drops `lym` and `none` rows and keeps the rest.** Pinned by `TestRenderActionsAt`, against literal expected lines. Not tautological.
6. **Each request's key names a registered config key.** Pinned by `TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest`, through its `CheckSettingKey` assertion (internal/orchcli/rolerequests_test.go:142).
7. **`roleRequests`, `keyOn` and the fail-open path on a read error.** No test. Not critical: a wrong answer only adds or drops a pointer line in guidance text. Not a finding.
8. **Every caller passes the full `Paths`** (start, resume, watcher). No dedicated test. The type checker enforces the signature, and only `orchPaths` wires the seams. Not a finding.

**Findings**

1. MEDIUM, design. internal/orchengine/prompt_test.go:395–398 (removed), against :459.
   - **Summary:** The diff removes a check on a test that exists at the base and adds no `Loosened-Check:` trailer. The old test asserted that the autonomy on-demand file contains all of `AutonomyTable()`. The new tests check only a header line in each autonomy file, so a levels file holding the header and a truncated or wrong body passes.
   - **Still held elsewhere?** No. `TestOverviewAutonomyTable_MatchesTheRenderer` compares docs/overview.md with `AutonomyTable()`, not with the rendered file.
   - **Fix:** In the `WritesEachOnDemandFileBesideTheRoleThatNamesIt` loop, assert `name == autonomyLevelsRoleFile && !strings.Contains(data, AutonomyTable())`.

2. LOW, consistency. `TestRenderRoleFile_RendersWhatTheWorktreeHasActive` (prompt_test.go:406) and `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt` (prompt_test.go:125).
   - **Summary:** Two narrow tests of one public function. The second is the nil-seam, every-request-on case of the first.
   - **Fix:** Merge them into one table-driven test. The nil-`Requests` case becomes a row that also runs the per-file checks: heading, no unfilled marker, named in the role.

3. LOW, consistency. internal/orchcli/rolerequests_test.go:145–147.
   - **Summary:** The `settablePerTask(key) == true` assertion pins today's config state, not behaviour the code relies on. If a module later marks one of these keys hub-only, `roleRequests` handles it correctly by falling back to `keyOn`, yet this test fails.
   - **Fix:** Drop that assertion. Keep the `CheckSettingKey` and coverage assertions.

**Tool calls**

1. `grep` for existing tests of `RenderActions` in `*_test.go`. My context did not show whether a broad renderer test existed that `TestRenderActionsAt` should merge into. None exists.

I created no throwaway repository.
