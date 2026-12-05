---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_describe.go#describeEntry
    summary: "When the clean gate holds the Describe lead, its findings text from verifytree.UncommittedFindings says \"Commit each one that belongs to the change\", which contradicts the Describe prompt's \"Never commit\" and its new undo rule; a lead that follows the gate commits an unreviewed source edit after code review."
    fix: "In describeEntry (internal/shedrecipe/entries_describe.go), after resolveGateSpec returns the row's gates, replace the Gate closure of each entry whose Name is \"clean\" with a closure that runs the original and, on a failed result, swaps its Findings for Describe-specific text. That text names the dirty paths and tells the session to put each changed file back as the task branch holds it, delete each file it created, never commit, and end its turn again. Build the paths list by calling verifytree.DirtyPaths(env.WorktreeRoot) inside the closure, or add a loomshed constructor (for example NewUndoGate(worktreeRoot)) beside NewCleanGate in internal/loomshed/cleangate.go that returns that text, and have describeEntry use it for the clean entry. Pin the new text with one row or assertion in the clean gate's existing test, internal/loomshed/cleangate_integration_test.go, if a loomshed constructor is added. Unverified: that cleangate_integration_test.go is the clean gate's only test; the code-tests lens named it, and the handler did not read it."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: contracts/stencils/landing/landing-template-describe.md:85
    summary: "The amended entry's routes keep the leftover edit: the row that made it commits it under its gate, or Finalize commits it as a fix commit. The diff makes the Describe session undo the edit and drop it, which neither route names and no Added after Discussion entry licenses. In the case the entry saw, the Describe session's doc-comment fix would be thrown away."
    fix: "Leave the code in place and defer this finding to the run's parent, who rules whether undoing the edit at Describe satisfies the entry. The writer's reason is in the change description: a commit made by Describe would land after code review, unreviewed. If the parent keeps the commit route, it files that route as a board note for a new task, since the record takes no new correction once this review has begun."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/loomrecipe/recipe_test.go#TestRecipe_DescribeRunsTheCleanGateFirst
    summary: "The new top-level test re-pins the darn and sampler Describe gates that TestDarnVerifyBudget's edited want rows already hold. Its one new check, gate order across every recipe, fits as a subtest of TestDarnVerifyBudget, which already holds the gate-order subtest for the tapestry Code-Burler-Fix row."
    fix: "Move the body of TestRecipe_DescribeRunsTheCleanGateFirst into internal/loomrecipe/darnrecipe_test.go as a t.Run subtest of TestDarnVerifyBudget, named for every recipe's Describe row running the clean gate before the description gate, beside the subtest \"on the tapestry recipe Code-Burler-Fix runs the clean gate before verify\". Delete the top-level test from recipe_test.go, and drop its reflect or shedrun imports there if nothing else uses them. Keep the darn and sampler want rows as they are, because the map comparison is exact and must include the clean gate."
---

### [MEDIUM] The clean gate's re-prompt tells the Describe lead to commit

**Location:** `internal/shedrecipe/entries_describe.go#describeEntry`

**Issue:** The Describe row now resolves the shared `clean` gate, `loomshed.NewCleanGate`, and sets no findings override or `Reprompt` on it.
On failure, that gate returns `verifytree.UncommittedFindings` (`internal/verifytree/verify.go:356`): "Commit each one that belongs to the change, delete the rest … and end your turn again."
The package doc `internal/loomshed/doc.go:51-53` states that behaviour.
The Describe stencil keeps "Never commit", and the diff adds "put each changed file back as the task branch holds it" (`contracts/stencils/landing/landing-template-describe.md:84-87`).
A held lead therefore gets a message from lym that contradicts its standing prompt.
If it follows the newer message and commits, the clean gate passes and an unreviewed source edit lands after Code-Review.
The change description's own design decision says the diff prevents exactly that outcome.
The stencil's pre-emptive bullet lowers the risk, but it is the only guard, so this is MEDIUM rather than BLOCKING.
The code-affected-set lens raised the same defect from the stencil's side, and the handler found it independently; this finding covers all three reports.

### [MEDIUM] The diff undoes the leftover edit instead of landing it by either route the entry names

**Location:** `contracts/stencils/landing/landing-template-describe.md:85`

**Issue:** The entry's Idea reads: "The row that made the edit commits it before it ends, enforced by its gate, or Finalize commits a leftover edit of the run's own agents as a fix commit and names it in the change description, instead of blocking."
Both routes keep the edit.
The diff adds a gate, which matches the first route's enforcement, but it has the session revert the edit rather than commit it.
The decision record carries no `Added after Discussion` entry for that change of route.
The edit's timestamps in the `gate-target-list-read-cost` worktree confirm the row in the Seen case: `internal/gatecli/doc.go` was modified at 14:29:46, inside the Describe row's 14:28:51–14:29:55 span.
Under this diff, that doc-comment correction would be dropped.
The writer's reason, that a commit made by Describe lands unreviewed, is sound, but choosing between it and the entry's routes is the parent's call.

### [LOW] The new recipe-wide gate-order test duplicates part of TestDarnVerifyBudget

**Location:** `internal/loomrecipe/recipe_test.go#TestRecipe_DescribeRunsTheCleanGateFirst`

**Issue:** `TestDarnVerifyBudget` (`internal/loomrecipe/darnrecipe_test.go:307-311`, `:339-342`) already pins `{"clean": 3, "description": 3}` on the darn and sampler Describe rows.
The new top-level test adds the hardener, jacquard and tapestry rows and the gate order, and that check fits as one more subtest of the broad test.
That broad test already pins gate order for a row in its tapestry subtest.

## Rejected

- Other agent rows ahead of Finalize, such as Code-Bouncer, Drift-Verify and PR-Review, carry no clean gate (lens:code-scope, LOW scope). Rejected: the entry addresses "the row that made the edit", the Seen case's row is Describe, and the diff gates that row. Nothing read shows another row editing the worktree, so extending the gate to read-only rows is no requirement of the entry.

## Focus verdicts

Every focus entry was driven to a verdict, and none was departed from:
- Undo instead of commit: F2.
- Registration and coverage of `clean` for the Describe engine: the name is registered through `resolveGateSpec`, and `WorktreeRoot` is wired. `_lym`, `.lym` and `.scratch` are symlinks into the weft that `info/exclude` keeps out of `git status`, so the description never trips the gate. No defect.
- Attempts and order: the gate spec is re-run in order at every arrival, so a later description fix that dirties a path is caught. After exhaustion, the row halts Stuck at Describe with the code file still dirty, as the change description states. No defect.
- Stencil: the new bullets agree with the existing rules. Restoring a file needs only read-only `git show` and the edit tool. The conflict with the gate's own message is F1.
- Perch test swap: no assertion was widened or removed, since `describeDone` is still asserted in both arms. Not a loosened check.
- Test economy: F3.
- Fixtures: the four recipes and the tapestry fixture are the only `engine: Describe` YAMLs, and the docs that name the description gate stay true. No defect.
- Root-Cause trailer and docs: the trailer names the defect the diff removes, and the recipe comments and the `internal/landingshed/doc.go` text match the order `describeEntry` builds, the row gates ahead of the table's gate. No defect.
