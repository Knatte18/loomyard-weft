---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/runplan/verifyparse.go#ParseVerifyRun
    summary: The fix keeps a positional parse instead of taking identities from something that survives interleaving, so on the log `lym gate test` writes it names the parent test with no failure message, and the new row does not reproduce that log's shape
    fix: "In ParseVerifyRun, when output holds the gate's failure report (gateslot.FailureReportHeader), take the test identities and their output from that report through gateslot's own report parser, and keep the positional parse only as the fallback for plain go test output that holds no report. gateslot.NamedFailedTests (internal/gateslot/runlog.go) names the top-level test only, so extend gateslot's parser to also return the failing test path the report line names and the failure's own indented output lines, rather than adding a second parser of the report in runplan (runplan already imports gateslot, see internal/runplan/verifyreport.go). Unverified: that the report line carries the full subtest path; the Goal states the report named the subtest, but the report line format in internal/gatecli/failurereport.go was not read. Then replace or add a TestParseVerifyFailures row in internal/websterengine/verifyparse_test.go in the gate's shape: the subtest's message lines, then `    --- FAIL: TestA/sub` indented, then another package's `ok` line, then `--- FAIL: TestA` at column 0, another `ok` line, `FAIL`, `FAIL\\tpkg/a`, then the failure report naming pkg/a TestA/sub; the row expects pkg/a.TestA/sub with the message lines as its Tail."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/runplan/verifyparse.go:112
    summary: Keeping the whole packageBlock across ok lines lets one failing package's headers, crashed and summarized flags leak into another failing package, adding identities and dropping ones the base code reported correctly
    fix: "In the positional fallback F1 keeps, stop carrying flags and headers from one failing package into another. Either reset crashed and summarized at an ok or no-test-files line while keeping tests, or attribute each header and flag to a package before it is credited; whichever is chosen, rewrite the inline comment at verifyparse.go:113-114 so it claims only what holds (it holds only when one package is failing, and a passing binary can still write a column-0 panic: or fatal error: line). Add TestParseVerifyFailures rows pinning each case: pkg/b `panic: x`, `ok pkg/c`, pkg/a `--- FAIL: TestA`, `FAIL`, `FAIL\\tpkg/a`, `FAIL\\tpkg/b` expects pkg/a.TestA and pkg/b only; pkg/b bare `FAIL`, `ok pkg/c`, pkg/a `--- FAIL: TestA`, `exit status 1`, `FAIL\\tpkg/a` expects pkg/a.TestA and the pkg/a package identity; and a failing test, a column-0 `panic:`, another package's `ok` line, then the package's `FAIL` line expects the package identity."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/loomshed/verifygate.go#outputAboveHeader
    summary: outputAboveHeader still starts a new block at every other package's ok line, so a test identity the parser now keeps across one is quoted to the fixer with empty output
    fix: "When F1 makes the parser carry the failure's output in Tail for the gate's log, failuresSection no longer needs outputAboveHeader for that log; otherwise change outputAboveHeader so an ok or no-test-files line of another package does not move blockStart (only another package's FAIL line closes a block), and add a loomshed test whose log puts another package's `ok` line between pkg's test output and header and pkg's `FAIL` line, expecting that output in the Failures section."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:38
    summary: "The change description understates the change: the blast radius says webster though the parser also feeds weaver, the loom verify gate, landing and failuretrace; the parser fix is called test-side; and Open risks names only header misattribution"
    fix: "In _lym/landing/summary.md set `**Blast radius:** verify`. Change line 3 so it no longer calls both defects test-side: the parser is production code read by every verify gate. Rewrite the Open risks bullet to the behaviour the diff leaves once F1 and F2 are fixed, naming any remaining case where a header or flag is credited to the wrong package."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/websterengine/batchfail_helper_test.go#failBatchFixture
    summary: Nothing fails when TestFailBatch reaches git again, since the fixture leaves Git nil, which means the real repository, and any checkout with .git hides the regression
    fix: "Set the fixture's Git field to a stand-in that calls t.Errorf on every method, defined in a _test.go file of package websterengine, and keep TestFailBatch_RecordsSuspectBlobs overriding it as it overrides PaneCwd and WorktreeRoot. Unverified: whether the existing fakeGit in internal/websterengine/gitfake_test.go can serve, since it is declared against websterengine.Git from the external test package while the fixture is in package websterengine."
---

### [BLOCKING] The parser does not survive the gate's interleaved log

**Location:** `internal/runplan/verifyparse.go#ParseVerifyRun`

**Issue:** The Goal asks the parser to take failing identities from something that survives interleaving, the gate's failure report or its structured results, or to have the gate write each binary's output contiguously.
The diff does neither: it keeps the positional parse and only stops resetting the block at `ok` and `?` lines, and no `Pattern-Departure:` trailer explains the departure.
In the log `lym gate test` writes, a subtest's `    --- FAIL: TestA/sub` header is indented and precedes its parent's column-0 header, with the failure message above it (`internal/gatecli/counters_test.go:208-212`).
`addHeader` drops that subtest because its parent is not yet recorded (`verifyparse.go:150`), and the parent's Tail is empty.
For the log the Goal quotes, the run now names `battencli.TestBattenIntegration_GoneTaskWorktree` with no failure message, while the gate's own report names the subtest.
The new test row uses plain `go test` order, the parent first and the subtest nested below, so nothing pins the gate's shape.
More headers now survive to be credited to whichever package prints the next `FAIL` line, the Goal's third effect, which the diff widens.

### [MEDIUM] Flags and headers leak between failing packages

**Location:** `internal/runplan/verifyparse.go:112`

**Issue:** With the reset gone, `crashed`, `summarized` and `tests` carry from one failing package into another across `ok` lines.
A panic in pkg/b before an `ok` line adds a spurious pkg/a package identity.
A bare `FAIL` from pkg/b hides pkg/a's missing summary, dropping a package identity the base code reported.
pkg/b's column-0 header becomes `pkg/a.TestB`, and a test name both packages share gives pkg/a's identity pkg/b's tail through `has`.
The new comment claims the block belongs to a package whose `FAIL` line is still to come, which holds only when one package fails.

### [MEDIUM] The loom verify gate quotes the kept test with no output

**Location:** `internal/loomshed/verifygate.go#outputAboveHeader`

**Issue:** `failuresSection` falls back to `outputAboveHeader` when a test identity's Tail is empty, the gate-log case.
`outputAboveHeader` moves `blockStart` at every other package's `ok` or `?` line (`verifygate.go:385-391`), so a header before such a line is not found and the fixer receives the identity with empty output.

### [MEDIUM] The change description understates what the diff touches

**Location:** `_lym/landing/summary.md:38`

**Issue:** `ParseVerifyRun` feeds webster, weaver (`internal/weaverengine/verify.go:166`, `strand.go:200`), the loom verify gate (`internal/loomshed/verifygate.go:335`), landing (`internal/loomcli/landingdeps.go:1255`) and failuretrace (`internal/failuretrace/trace.go:56`), so `webster` names less than the diff can break.
Line 3 calls both defects test-side, but the parser is production code.
The Open risks bullet omits the flag leakage F2 describes.

### [LOW] The git-free fixture has no guard

**Location:** `internal/websterengine/batchfail_helper_test.go#failBatchFixture`

**Issue:** The fixture's new comment holds: `TrackedRel` returns before `IgnoredPath` for a path outside the worktree root.
But `Git` stays nil, the real repository, so a regression that reaches git again passes in every checkout and fails only in a tree with no `.git`.

## Rejected

- code-scope F2, the fixture avoiding git instead of building a repository as the Idea suggests: the Idea is a suggestion, the Seen outcome is met, and a tier0 test that spawns no process fits the repository's tier rule better; the blob path stays covered by the tier1 test.
- code-tests MEDIUM on the new row's shape and LOW on the unpinned `crashed` flag: duplicates of F1's and F2's test rows.
- code-correctness LOW on a passing binary's column-0 `panic:` line: folded into F2's comment fix.
