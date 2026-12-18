All five listed failures are fixed in one commit, `fix: seed rubric fragments in the rubric test and follow the discussion heading move`.

- `TestLoomRubrics` (discussion-review, code-review and plan-review rows): the test wrote only the rubric into its temp directory, so the rubric's `loom-fragment-run-limits` and `loom-fragment-card-claims` includes could not resolve.
  The test now writes every registered stencil default into the directory.
  No assertion was loosened.
- `TestStencils_MarkerPositions` (discussion decision record path and support log path rows): the `## What you may write` heading moved from the discussion template into `loom-fragment-design-write-limits`.
  Both markers now sit in the template under `## Step 5 — Write the three output files`, and the two rows name that heading.
  Each row still asserts its marker lies in a named section.

`lym gate test --gate darn-write` passes: tier1 3079 passed and 0 failed, guard tier0 212 passed and 0 failed, vet clean.
Nothing was left unfixed, and the worktree is clean.
