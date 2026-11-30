```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set-based searches for F1, F2 and F3 and check that the fix covers every member.

**Findings left unchecked:** none. F2 (sites describing the Queue cell), F1 (tests of the adopt-hold start order) and F3 (range commits needing a `Root-Cause:` trailer) were all rerun.

- **F2:** covered. `docs/overview.md:504` was the one stale description. The search of `docs`, `internal`, `cmd`, `plugins` and `*.md` found no other.
- **F3:** covered. `b23e253e2` carries the trailer.
- **F1:** the three regressions its summary names are caught at `startOrder`, with one gap below.

**LOW:** `TestStartPlaces` / `StartPlaces` in `internal/boardengine/export_test.go` and `render_test.go`: no test pins that the render hands the board's holds to the start order.
- The seam calls `newBoardView(...).startOrder(tasks, holds)` directly, so it bypasses `renderFiles` (`render.go:132`).
- Every test call of `Render` and `RenderToDisk` in `internal/boardengine` and `boardtest` still passes `nil` holds.
- Passing `nil` at `render.go:132`, or from `renderOwnerWrite` (`ownerset.go:335-347`), would therefore pass these tests. I read this from the call sites and ran no mutation.
- The F3 trailer names that half of the defect: "the render was never handed the board's adopt holds".
- The review's proposed seam does not reach it. Closing the gap would take a seam over `renderFiles` or a check of the rendered cell, and the review's reasoning avoids pinning the README's layout.

**Tool calls**
1. `git grep` for Queue cell wording with an `_lym` exclude: failed on the pathspec. My context lacked a repo-wide F2 search.
2. `git grep` for `startOrder`, `StartPlaces`, `queueCell` and `HoldOf`: the sites and tests of F1, which my context held only for `boardengine` non-test files.
3. `git log` of `3f8289d59..HEAD` with `Root-Cause` trailers: my context showed only the last three commits' trailers.
4. `git grep` for Queue cell wording over `docs`, `internal`, `cmd`, `plugins` and `*.md`: the rerun of call 1.
5. `git grep` for test calls of `Render` and `RenderToDisk`: my context lacked the arguments in the other test files.
