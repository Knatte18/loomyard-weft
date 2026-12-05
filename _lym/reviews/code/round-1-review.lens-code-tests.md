```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds, I named the test that would catch a break in it, and checked for narrow or redundant tests.

**Critical behaviour → test that pins it**

1. **A tag with the same tree on origin no longer counts as work.** The tag still counts when origin holds it under another tree. Pinned by `TestCommand_HubWithoutItsBoltNamesTheResetClone/OldLayout` at `internal/fabriccli/reconcile_missingbolt_integration_test.go:189-206`.
   - If the tree comparison is dropped, the count reads 2.
   - If every differing tag is dropped, nothing is counted.
   - Either break fails the `"1 commit(s) of <records> that origin lacks"` check.
2. **Origin's commits the store lacks are fetched into FETCH_HEAD before the trees are compared** (`internal/fabricengine/clone.go` `tagsOriginLacksByTree`, the `fetch` branch). No test pins this — see the finding below.
3. **A failed fetch, or a tree that cannot be read, still counts the tag as work.** This guards against data loss. A break in the direction that loses data, a tag wrongly counted as pushed, is caught by the `archive/other-tree` row (item 1). A failed fetch itself is not driven, but it fails safe and is a single branch, so that is no finding.
4. **The flat-profile carry replaces only flat profiles the template names.** It keeps per-recipe profiles, unnamed flat profiles, aliased ones, comments and other entries. This guards against losing hub data. Pinned by `TestReinterpretFlatProfiles` in `internal/runprofile/reinterpret_test.go`, in these rows:
   - "a flat profile the template names takes the template's profile"
   - "a flat profile the template does not name is flagged and kept"
   - "…written through an alias…"
   - "a profile of one block per recipe is kept"
   - "the shipped template is kept"
5. **The flat-profile carry runs first among the profiles reinterpretations.** Pinned by `TestLookup_ProfilesCarriesTheJacquardBlocksReinterpretationLast` at `internal/configreg/configreg_test.go:116`.
6. **A one-time marker stops the carry from running twice.** This is generic `applyReinterpretations` machinery (`internal/hubreconcile/reinterpret.go:57-60`), which the diff does not change, so the existing hubreconcile tests cover it.
7. **The old-layout NoBoard reason reaches the config refusal and the `lym fabric reconcile` refusal.** Pinned by the `OldLayout` row: the `pairs` config-load check at `:160-168` and the `wantReconcile` check at `:171-177`. These are refusal texts, not critical, but they are covered.

**Narrow or redundant tests:** none. `TestReinterpretFlatProfiles` follows the file's layout of one table test per reinterpretation (four top-level tests). The tag-tree case is a row extension of an existing broad test, not a new test.

**Findings**

- **severity:** MEDIUM
  **class:** design
  **location:** `internal/fabriccli/reconcile_missingbolt_integration_test.go:195-199`
  **summary:** The tag-tree case builds origin's rewritten commits inside the records store itself (`gitkit.Git(t, records, "commit-tree", …)`), so the store already holds them. `HasCommit` is then true, and the fetch in `tagsOriginLacksByTree` (`internal/fabricengine/clone.go`, the `if len(fetch) > 0` block) never runs. That fetch is the path the bug's own case takes: a hub whose store never fetched origin's rewritten tag commits. A break there would go unnoticed, because a failed fetch only logs a warning and the tag counts as work. Examples are a wrong refspec, a dropped `--refmap=` that lets the fetch write refs, or a missing fetch. The fix would then stop working, or the fetch would start writing refs, and no test would fail.
  **fix:** Build the rewritten commits in origin rather than in the store, for example `gitkit.Git(t, h.RecordsBare, "commit-tree", originTree, "-p", <pushed HEAD sha>, …)` and `update-ref refs/tags/<tag>` in the bare repository. The store then lacks them, so the row drives the fetch into FETCH_HEAD. Assert as well that the store's refs outside `refs/tags/` are unchanged after the reset refusal.
  **evidence:** `internal/fabriccli/reconcile_missingbolt_integration_test.go:196-199`; `internal/fabricengine/clone.go` (diff lines 395-405); `internal/gitrepo/refscan.go:288`

**Out of my lens, for the correctness lens:** `flatProfile` treats a per-recipe profile whose module block is null (for example `light: {darn: {darn: }}`) as flat. No row covers that shape, so if it is a real misdetection, it would replace a user's profile without any test failing.

Throwaway repositories created: none.

**Tool calls**

1. A grep across the fabricengine tests, the hubreconcile test wiring, the count of `runprofile/reinterpret_test.go` top-level tests and the configengine refusal tests. My context did not show which existing tests cover tags, the reinterpretation walk and the absent-base refusal.
