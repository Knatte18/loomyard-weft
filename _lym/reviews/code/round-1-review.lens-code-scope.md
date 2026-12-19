```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to the goal points and the `Added after Discussion` entry.

**Per change:**
- **C1** adds the bullet "for a fix that puts a file or directory in a new place…" to the list of facts a `fix` must read first, at `contracts/stencils/burler/burler-review-format.md:41-44`. It traces to goal point 1: the review stage states the login-file placement rule as a fact it checks, so a proposed fix does not put the file under a root the policy grants. The bullet widens the rule from the login file to any check that refuses a place. That serves the same purpose, and the summary's design decision names the widening, so it is not unrequested scope.
- **C1a** changes the end of the previous bullet from `.` to `;` at `burler-review-format.md:40`. C1 forces this edit to keep the list's punctuation.

**Per decision:**
- **Goal point 1** ("Make the review stage state the login-file placement rule as a fact it checks…"): C1 builds it. The bullet states that tenter refuses a start whose policy grants reach a login file, and that a stand-in never lies under a root the agent policy grants, such as lym's temp root.
- **Goal point 2** ("Or surface the protected-file rule to review and fix agents…"): the goal offers this as an alternative to point 1 ("Or"), so no change has to build it. C1 is also in the format the fixer reads, through `composeFixPrompt`, which renders `renderReviewFormat` (`internal/burlerengine/prompt.go:219-227`).
- **Added after Discussion (parent, 2026-12-18), "No test seam: the fix is stencil prose only"**: the diff matches it. It lands the bullet and adds no test (diffstat: 1 file, `contracts/stencils/burler/burler-review-format.md`).

**Findings:** none. Every change traces to a goal point or is forced by one. Goal point 1 is built, and goal point 2 is an alternative the goal does not require.

Tool calls: none. I created no throwaway repositories.
