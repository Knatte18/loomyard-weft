```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, which finds for each behaviour the diff adds or changes the test row that would fail if that behaviour broke.

**Per behaviour, the test that pins it:**
1. The check accepts a `jacquard` part. Pinned by the valid row of `TestCheck` (`internal/raddleparser/check_test.go`), because the fixture's parts now name `RecipeJacquard` (`internal/raddleparser/fixture_test.go:49,55`).
2. The check refuses a part naming `tapestry` as `recipe-invalid`. Pinned by `TestCheck/TapestryPartIsRecipeInvalid` (`check_test.go:94`).
3. The check accepts a `darn` part that has a darn profile. Pinned by `TestCheck/DarnPartPasses` (`check_test.go:95-98`), which expects no findings.
4. The refusal detail names jacquard and the way forward. Pinned by `TestCheck_DetailNamesTheWayForward/TapestryPartNamesJacquard` (`check_test.go:200-203`). This is a refusal message, which `PATTERN-refusal-way-forward` requires a test to assert, so it is not static prose.
5. The raddle context lists the profiles that hold a jacquard block and those that hold a darn block. Pinned by `TestRaddleBoardContext` (`internal/loomcli/raddlecontext_integration_test.go:109-112`, tier 1): `Profiles[jacquard]` would be empty if the listing named another recipe.
6. The Raddle-File producer copies each part's recipe into its board entry. Pinned by `TestRaddleFile/EachShapeFilesOnceWithItsStepsInOrder` (`internal/loomshed/raddlefile_test.go:323-325`, tier 0), across the tapestry, tasks, project and beam shapes.
7. The board stores a filed part with recipe jacquard, the discussed flag and its record, and stores a filed project with no recipe. Pinned by `TestFileRaddle` (`internal/boardengine/raddlefile_test.go:215-227`, tier 0). This meets D6's tier-0 criterion.
8. Filing re-runs the check and sends back a proposal that fails it, which covers an approved proposal with a tapestry part. Pinned by the send-back rows of `TestRaddleFile`, which plant check findings (`raddlefile_test.go:363`). The tapestry case is items 2 and 6 combined, and both are pinned, so it needs no row of its own.
9. The stencil, spec, rubric, glossary and docs wording is static prose and exempt.

**Findings:** none.

- None of the expected values is computed by the code under test; each is a named constant or a literal.
- The new assertion that a project has no recipe covers a project filed as a new entry. That is a different case from the family-project assertion at `internal/boardengine/raddlefile_test.go:402`, so it duplicates nothing.

Tool calls:
1. Grepped the send-back rows in `loomshed/raddlefile_test.go`, the test names in `boardengine/raddlefile_test.go` and the profile setup and tier in `raddlecontext_integration_test.go`. My context did not hold the send-back rows, the test owning line 402, or the integration test's tier and fixture.
