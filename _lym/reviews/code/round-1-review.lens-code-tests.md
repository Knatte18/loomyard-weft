```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Per critical behaviour, the test that pins it**

1. **Every recipe's Describe row runs `clean` before `description`.** A row without the gate lets a Describe session leave a dirty worktree, and Finalize then halts on it.
   - Pinned by `TestRecipe_DescribeRunsTheCleanGateFirst` (`internal/loomrecipe/recipe_test.go:500`). It walks `shedrun.RecipeNames()`, so it covers darn, hardener, jacquard, sampler and tapestry (tapestry through the jacquard block), and it checks the gate order.
   - `TestDarnVerifyBudget` (`internal/loomrecipe/darnrecipe_test.go:307-311` and `:339-342`) also pins the darn and sampler Describe gate sets, without their order.
2. **The `clean` gate fails while the worktree has an uncommitted or untracked path, and names those paths.** The diff leaves this unchanged. It is pinned by `internal/loomshed/cleangate_integration_test.go`.
3. **The Describe engine puts the row's gates ahead of the table's own Describe-Review gate** (`internal/shedrecipe/entries_describe.go:56`). The diff leaves this unchanged. The diff only adds a `clean` element to the row's `gates` list, which reuses the same resolution path that `description` already went through. A break here would not come from this diff, so I raise no finding.
4. **`TestEscalation_PerchBudgetOneWithAutoAccept` (`internal/loomrecipe/escalation_test.go:328-330`):** Describe is swapped for `fakeAlwaysDoneProducer`.
   - The test still asserts `describeDone == 1` on accept and `0` otherwise, so it still checks "the accept reaching Describe", which is what its name and message state.
   - The test's subject is the perch budget and auto-accept. Running the real Describe body was incidental to it.
   - No assertion is widened or removed, so I raise no finding in this lens.

**Findings**

- **LOW, consistency**, at `internal/loomrecipe/recipe_test.go:496-527`: `TestRecipe_DescribeRunsTheCleanGateFirst` is a narrow new top-level test.
  - Its darn and sampler coverage duplicates the edited `want` rows in `TestDarnVerifyBudget` (`internal/loomrecipe/darnrecipe_test.go:307-311`, `:339-342`). Those rows already pin `{"clean": 3, "description": 3}` on both Describe rows.
  - The one recipe-wide gate-order check could instead be a subtest of `TestDarnVerifyBudget`, beside its existing subtest "on the tapestry recipe Code-Burler-Fix runs the clean gate before verify". That subtest already pins gate order for one row of one recipe.
  - Fix: either move the recipe walk into that broad test as a subtest, or drop the two Describe `want` rows' `clean` entries from `TestDarnVerifyBudget` so the coverage is not held twice.
  - Evidence: `recipe_test.go:500-527` and `darnrecipe_test.go:307-311, 339-342`, plus the tapestry subtest header that follows them.

No other findings.

Tool calls:
1. Grepped the `func Test` list of `internal/loomrecipe/recipe_test.go` and searched for the clean gate's tests. My context lacked the file's other top-level tests and the location of the clean gate's own test.

I created no throwaway repositories.
