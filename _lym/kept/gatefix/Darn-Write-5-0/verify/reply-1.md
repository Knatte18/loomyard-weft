Both listed failures are fixed in one commit, `fix: read a board entry's stored former recipe name as arras on load`. `lym gate test --gate darn-write` now reports 0 failed.

- **`boardengine.TestLoad_ReadsTheArrasRecipesFormerNameAsArras`**
  - Cause: this was a product bug. `Store.Load` decodes entries through `taskFields`, which skips `Task.UnmarshalJSON`, so the former-name mapping never ran.
  - Fix: `internal/boardengine/store.go` now applies `shedrun.CurrentRecipeName` to each decoded entry's recipe in `loadedStoreFile.UnmarshalJSON`.
- **`shedcli.TestRecipes_KeySet`**
  - Cause: the expected list was in the pre-rename order, but the test compares against sorted keys.
  - Fix: `internal/shedcli/table_test.go` now lists `arras` first and the subtest name matches. No assertion was loosened.

I left nothing and chased nothing outside the report. The gate did not lint comments, so `lym loom lint-comments` was not run. The worktree is clean.
