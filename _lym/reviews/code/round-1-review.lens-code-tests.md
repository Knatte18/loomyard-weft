```yaml
lens: code-tests
outcome: reported
```

My lens was code-tests: for each behaviour the diff adds that guards something critical, find the test that would catch its break.

**Critical behaviours and the tests that pin them:**

- **Board-tidy prompt renders with the fragment's plain include written in place** (`internal/dobbyengine/tidy.go:91`, now `stencilstore.ReadForEngine`). Pinned by `TestTidyPrompt` (`internal/dobbyengine/tidy_test.go:451`). It seeds the real stencils and requires `TidyPrompt` to return no error and no leftover `{{`. If the reader went back to `stencilstore.Read`, `stencil.Fill` would get an unresolved `{{template "loom-fragment-no-record-later"}}` and either fail the fill or leave `{{` in the prompt. Covered.
- **Reflection prompt renders with the fragment written in place** (`internal/frictionengine/spec.go:78`). Pinned by `internal/frictionengine/reflect_test.go:165`, which calls `buildReflectionSpec` and fails on an error, and by `internal/shuttleparity/producers_test.go:559`, which calls `RenderReflectionPrompt`. A reversion fails the fill in both. Covered.
- **The fragment is registered and embedded, with no marker** (`contracts/stencils/stencils.go:251-255,1038`). Pinned by `TestRegistry_MatchesOnDiskTree` (`contracts/stencils/registry_test.go:118`) and by the new row in the existing table test `TestStencils_TopLevelMarkers` (`contracts/stencils/markers_test.go:50`). The diff adds no new test function. Covered.
- **The plain includes in the darn writer, Plan-Write, Discussion-Write chair and sampler stencils.** These read through paths that already resolved sibling fragments: `ReadSet` for the seat stencils and `ReadForEngine` for the sampler. They are static prose, which the lens exempts. No finding.

**Findings:** none. The diff adds no narrow test that a broad one could hold, and no assertion on the fragment's prose. The only test change is one table row.

Tool calls:
- One grep for tests of `RenderReflectionPrompt` and `buildReflectionSpec`, and for the registry test names. My context lacked the reflection prompt's tests and the registry test's function names.

I created no throwaway repository.
