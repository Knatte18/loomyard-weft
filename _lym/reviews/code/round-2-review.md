---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "isSubtestCall in internal/testreach/testcounts.go counts a two-argument Run call only when its second argument is a function literal over one *testing.T or *testing.B, or its receiver is an identifier naming such a parameter of an enclosing function. The row ATwoArgumentRunCountsOnlyWhenItStartsASubtest pins runner.Run(args, dir) at no count, and s.Run with a literal, t.Run with a named function and b.Run inside a closure at one each. The TestCounts doc comment, testreach/doc.go, budgetdoc.go, PATTERN-test-speed.md and the change description state the same rule."
  - id: F2
    status: resolved
    answer: "readTestCounts now judges a package with no test file at the merge base against the base text of the test files renamed into it, read through impactset.RenamedPaths. A pure git-move passes, which TestBudgetFindings_OverAHubsBranches pins with the a to b move. The fixer's reason for not summing the source packages' whole counts holds, and budgetdoc.go and PATTERN-test-speed.md state the rule the code applies."
  - id: F3
    status: resolved
    answer: "checkTestCounts passes a count only on PackageBaselines.RaisedBy for the call's own slug, or on any holding rise when the worktree holds a batch's chain commit, read from fabricengine.ReadHeadDetached. execution.slug comes from originSlug, which yields the same location.WorktreeName that baseline raise records, so the two match. The integration test pins another task's rise standing, the chain commit passing and the task's own rise passing. The checkTestCounts doc comment, budgetdoc.go, the raise Long help and PATTERN-test-speed.md all state the own-task rule and the chain-commit exception."
  - id: F4
    status: resolved
    answer: "BudgetStopLead now names the merge base's test count, BudgetAdviceReturning adds the row-or-assertion step and widens the raise clause to a cost or a test count, and the BudgetOnly doc comment matches. A test count finding never sets BudgetBaselinesBehind, since findingPackages takes behind only from cost findings, so a count-only stop gets the row-or-raise way forward."
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "budgetFindingPrefix, BudgetLine, FindBudgetFindings and gateslot/doc.go now name the test count, as do the budget-only comments and help in landingshed, websterengine, weaverengine, webstercli, gatecli/detachfixer.go and loomshed/verifygate.go."
  - id: F7
    status: resolved
    answer: docs/overview.md now gives the raise verb as the stated rise of test packages' cost or test count and lists the run record's test count findings in the gateslot entry.
  - id: F8
    status: resolved
    answer: "The bug-entry sentence now opens with \"Where the gate counts tests,\", the qualifier the test-economy stencil uses."
findings:
  - id: F5
    carries: F5
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-test-speed.md
    summary: "The arbiter's ruling on F5 asks for a sentence in the test count section of pattern/PATTERN-test-speed.md saying a test count rise also drops the package's cost baselines until the landing sets them again. The section `## A package holds to its test count` has no such sentence: its last bullet says only that the rise passes the count in the task's own calls and on a batch's chain commit until the task lands."
    fix: "Carrying the ruling \"Ruled by arbiter on 2026-12-19, on finding F5, at round 1 at Code-Bouncer of run test-growth-guard: Option (a): keep the one raise verb, so a test count rise also drops the package's cost baselines until the task lands. Do not add a count-only raise kind. The fixer adds a sentence to the test count section of pattern/PATTERN-test-speed.md saying the rise also drops the package's cost baselines until the landing sets them again.\" In pattern/PATTERN-test-speed.md, section `## A package holds to its test count`, last bullet (the one opening `A change that needs a new top-level test states why with`), add after `The rise passes the count in that task's own calls, and on a batch's chain commit, until the task lands.` the line `The rise also drops the package's cost baselines until the landing sets them again.` Leave the code as it is; gateslot.RaiseBaselines already replaces the package's PackageBaseline with the raise alone."
---

### [MEDIUM] PATTERN-test-speed's test count section lacks the sentence the F5 ruling asks for

**Location:** `pattern/PATTERN-test-speed.md`, section `## A package holds to its test count`, last bullet.

**Issue:** The arbiter ruled option (a) on F5: keep one raise verb and state in the test count section that the rise also drops the package's cost baselines until the landing sets them again.
The code matches the ruling: `gateslot.RaiseBaselines` writes `PackageBaseline{Raise: ...}` and drops the tier baselines.
The raise Long help in `internal/gatecli/baselineraise.go` says so, and the cost ratchet section of the pattern file says the rise drops the package's baselines.
The test count section never mentions the effect, though the ruling names that section.
A writer who reads only that section to add one test would not learn that the raise also opens the package's cost ratchet.

## Observations below the incremental bar

This round is incremental, so a new finding must be BLOCKING and sit on a changed hunk.
None of the items below is BLOCKING, so none is raised as a finding.
They are recorded for the parent to weigh as board notes.

- **A test-preserving merge of packages draws a false test count finding.**
  `readTestCounts` in `internal/gatecli/testcounts.go` adds the renamed-in files' base counts only when the head package has no test file at the merge base.
  Take a change that git-moves `b/b_test.go` into an existing package `a`.
  Package `a` is then judged against its own base files alone, so it rises by `b`'s whole count and fails the gate, though no test was added.
  The only way out is a raise, which also drops `a`'s cost baselines.
  A split into a new package draws the same finding when git does not see the new file as a rename, because the source file stays.
  A genuinely new package with tests is judged against 0 and needs a raise, which matches the documented rule.
- **A test count halt under `full` autonomy takes a re-run that cannot pass.**
  `HaltKind.Transient` in `internal/landingshed/handback.go` stays true for `HaltBudgetOnly`, which the test count now shares.
  The added doc comment line, `A test count finding shares that kind, and a second run finds it again.`, contradicts the method's own contract: a halt that can pass when the gate runs again with nothing changed.
  The cost is one wasted landing gate run per such halt.
- **A missing space in a log message.**
  `logBatchGivenUp` in `internal/landingshed/finalize_batch.go` logs `...cost baseline or test count,so the batch is given up...`, with no space after the comma.

## Focus notes

- Focus 1, which calls count as subtests: the code, the `TestChangedTests` rows and every listed text agree (see F1).
  Shadowing a `*testing.T` name with a parameter of another type keeps the outer name in `testers`, but no realistic test does this.
- Focus 2, the base count of moved or renamed packages: a pure move is correct.
  A merge into an existing package and a split are noted above.
  A rename counts only once git tracks the new path, as the `RenamedPaths` doc comment says, so an unstaged hand move draws a finding until it is staged.
- Focus 3, whose raise lifts a finding: two tasks each lift only their own count.
  A raise that has expired lifts nothing, because `RaisedBy` and `Holds` both test `holds(now)`.
  All four texts state the same rule (see F3).
  The pattern file's line `until the task lands` leaves out the lapse after `BaselineRaiseHold`, which the raise help does state.
- Focus 4, the cost effect of a count raise: the code drops the cost baselines, and the raise help states it.
  The test count section of the pattern file does not, as F5 says.
- Focus 5, the verify stop text for a count-only stop: `BudgetStopLead` names the merge base's test count.
  The way forward through `BudgetAdviceReturning` names a row or an assertion and a raise for a test count.
  The text reaches websterengine's `failBudget`, landingshed's halt reasons and weaverengine's `budgetFindings` alike.
- Focus 6, the budget texts: every listed comment and help now covers the test count.
  The stencils qualify the rule with `Where the gate counts tests`.
  The Go-side texts, in budgetdoc.go and the pattern file, give the condition in full: the calls the cost ratchet judges, a parent branch and touched test files.
