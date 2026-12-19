---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/hubreconcile/ensure_integration_test.go:222
    summary: The staleHub doc says every test of the package copies it, but the package's tier0 tests copy no hub, and the sentence pins a consumer list a later registration silently falsifies
    fix: "In the staleHub doc comment at internal/hubreconcile/ensure_integration_test.go:222, replace the line `// Every test of the package copies it, so the test binary builds one hub template.` with `// It is the package's one hub template, so the test binary builds it once.`, keeping line 223 as it is."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The Design decisions bullet says a fold saves about one process per test, leaving out the per-subtest setup a fold could share
    fix: "In _lym/landing/summary.md, under ## Design decisions, first bullet, replace `So folding the tests of one hub into a flow saves about one process per test.` with a sentence that counts the per-test setup a fold could share too. Example: `So folding the tests of one hub into a flow saves the copy's one process per test, plus the setup a test's subtests each repeat: four git calls of commitBoardBeamSettings per subtest of TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto, and the setup walk of each subtest of TestEnsure_UnpushedHubWideCommit, which a shared fixture must undo again by resetting state.` The count of four git calls rests on gitkit.CommitFile making three git calls (internal/gitkit/query.go:172-174, read by the scope lens) plus the remote remove at ensure_integration_test.go:893. Keep the bullet's conclusion only if it still holds against the 836 total."
---

The diff deletes `newPrimeOnlyHub` and moves its call sites onto the `pair-a` template, so the test binary builds one hub template where it built two.
The decision record asks for fewer per-test builds, folded into a few flows, and lets the writer decline the folding when it sheds little, provided the change description says so.
The summary invokes that clause and states processes, git calls and top-level tests before and after.
Those figures match `lym gate report`'s `package_costs` for `internal/hubreconcile`: the tier2 baseline holds 880 processes and git calls, and septim's newest run 836.
No assertion is loosened, no test is removed and no production code changes.

### [LOW] staleHub doc claims every test of the package copies it

**Location:** `internal/hubreconcile/ensure_integration_test.go:222`

**Issue:** The new line reads `// Every test of the package copies it, so the test binary builds one hub template.`
The package's tier0 tests in `carry_test.go`, `decide_test.go`, `stamp_test.go` and the others copy no hub, so the claim is false as written.
It also ties the doc to the package's current set of callers, which `scribe:prose`'s rule against pinning a perishable specific forbids: a later registration of a second template falsifies the sentence and nothing catches it.
The second added line, on a prime-only test also walking the pair, holds for every moved test: the code-correctness lens ran each one, and the walks that mail nothing or commit nothing on the board would fail if the pair moved anything.

### [LOW] The reason given for declining the fold leaves out shared setup

**Location:** `_lym/landing/summary.md`

**Issue:** The first Design decisions bullet says a copy starts one git process, `foldRelocatedBinding`'s amend (`internal/hubforge/template.go:532`), and concludes that a fold saves about one process per test.
That leaves out the setup each subtest repeats on its own copy: `commitBoardBeamSettings` in each of the four rows of `TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto` (`ensure_integration_test.go:1174`), and `arrangeUnpushedHubWide`'s delete commit, push and whole walk in each subtest of `TestEnsure_UnpushedHubWideCommit` (`ensure_integration_test.go:1283-1313`).
The record lets the writer decline the fold when it sheds little, and the decline may still hold against 836 git calls once a shared fixture's reset steps are counted.
But the figure offered for it is understated.

## Rejected

- Scope, the folding the record asks for that the diff does not make: the record's own fallback clause lets the writer land only what clearly cuts cost, and the summary says why it folded nothing. Only its reasoning is wrong, which F2 covers.
- Merge danger `two-way` with blast radius `tests`: the diff changes only one test file and no record, config or outward push, so the call holds.
- A rise in CPU time, 6.80 s to 7.33 s: the record measures processes and git calls only, and the summary states the rise and claims no CPU saving.
