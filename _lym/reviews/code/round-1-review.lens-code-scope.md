```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record, which is the only answer key.

**Decisions.** The record has no `Added after Discussion` entries, so the Goal's points are the full list.
- **G1:** In `lymProgram` (`tools/deploy/main.go`), set `staticBuildTags` and `staticLinkFlags` for the dev lym too whenever `runtime.GOOS != "darwin"`.
- **G2:** Update the `DevLym` row of `TestBuildCommand_ProductionLymLinksStatically` and its doc comment.
- **G3:** Measure the time of a static dev build against today's build.

**Per change**
- **C1, `tools/deploy/main.go:147-158`:** `lymProgram` applies the static tags and link flags outside darwin whatever the build. Traces to G1.
  - It also drops the `dev` parameter. With the `!dev` term removed, that parameter would go unused, and the repository's rule is to delete what is unused, so G1 forces the drop.
  - The caller at `main.go:83` changes because the signature changed, so it is forced too.
  - The ldflags channel stamp at `main.go:78-82` stays as it was, so a dev build still differs from a production one only by its stamp.
- **C2, `tools/deploy/main_test.go:240-271`:** traces to G2.
  - The test is renamed to `TestBuildCommand_LymLinksStatically` and its production and dev rows collapse into one check.
  - The rename and the collapse go further than updating the `DevLym` row, but C1 forces them. With no `dev` argument both rows would call the same `lymProgram()` and pin the same argv, and the old name "ProductionLym" would be stale.
  - The doc comment's rewrite is the doc-comment update G2 asks for.
- **C3, `tools/deploy/doc.go:8-10`:** C1 forces this. The package doc stated that only the production lym is linked statically, which C1 makes stale.

**Per decision**
- **G1:** built by C1.
- **G2:** built by C2, in a form C1 forces.
- **G3:** no hunk builds it. The measurement lives in `_lym/landing/summary.md` under `## Build time`, a table of three dynamic and three static warm-cache runs, so the item is carried out, though not in the committed diff. Whether that measurement reached the changed path is a question for the rubric's measurement bullet. The summary itself says the cache already held the static variant's packages. That is outside this lens; I'm noting it for the handler.

**Findings:** none. Every hunk traces to G1 or G2, or is forced by one of them, and every Goal point is built.

**Tool calls:** none. The reading manifest already held the diff, the record, the board entry, the summary and the commit log.

**Throwaway repositories created:** none.
