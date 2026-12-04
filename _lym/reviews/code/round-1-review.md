---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/beamcli/dobbyintake_realgithub_test.go:77
    summary: "The record step's ImportRequest carries no Labels and issue #5 has no labels on GitHub, so ImportIssue refuses it (\"issue #5 carries no type label the board knows\") and the test fails whenever a token is set; it never reaches the filter assertion the board entry asks for."
    fix: "In TestUnrecordedOpenIssuesOf_RealGitHub, add `Labels: []string{\"enhancement\"}` to the `boardengine.ImportRequest` literal named `record`, beside `Slug` and `Untrusted`. `enhancement` is one of the board's type labels the refusal lists (sketch, bug, enhancement). Then run `GH_TOKEN=$(gh auth token) lym gate test --tier 4 ./internal/beamcli -- -run TestUnrecordedOpenIssuesOf_RealGitHub -v` and confirm it reaches and passes the after-record comparison; a run without a token only skips and proves nothing. Unverified: whether the import then also needs F3's replayer registration, since the run stopped at the label refusal before the save."
    origin: lens:code-correctness
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/beamcli/dobbyintake_realgithub_test.go#authoredByOther
    summary: "authoredByOther is a line-for-line copy of untrustedFor in internal/hubissues/hubissues_realgithub_test.go, which PATTERN-test-isolation forbids (test support of two packages is never duplicated per package); it also restates production `untrusted` over the authors ReadIssue returns, so a break in author extraction passes unseen."
    fix: "Delete `authoredByOther` and its doc comment from internal/beamcli/dobbyintake_realgithub_test.go. Add beside `realPinnedIssue` a constant `realPinnedAuthor = \"Knatte18\"` with the doc comment `// realPinnedAuthor is the login that opened the pinned issue and wrote its one comment.` (GitHub shows Knatte18 as the author of issue #5 and of its comment). Extend the `ReadIssue(realPinnedIssue)` precondition so it also fails unless `pinned.Issue.Author == realPinnedAuthor && pinned.Comments[0].Author == realPinnedAuthor`, naming realPinnedAuthor in the Fatalf message. Build the expected entry as `intakeagent.ListedIssue{Number: realPinnedIssue, Untrusted: login != realPinnedAuthor}`. Rewrite the test doc line `The pinned issue is judged untrusted exactly when its author or its comment's is not the token's login.` to `The pinned issue is judged untrusted exactly when the token's login is not the author of the issue and its comment.` The `hubissues` and `slices` imports stay in use."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: internal/beamcli/dobbyintake_realgithub_test.go:72
    summary: "The test writes the board through ImportIssue without boardkit.InstallReplay(t), which every other board-writing test of the package calls first; in a tier4 binary no other test registers the Bolt replayers."
    fix: "Add `boardkit.InstallReplay(t)` right after `t.Parallel()`'s token-skip check and before `hubforge.CopyHub`, importing `github.com/Knatte18/loomyard/internal/testkit/boardkit`, as `internal/beamcli/dobbyintake_integration_test.go` does. Unverified: whether this write path reaches the run ledger without it, since the token run stopped at F1's refusal."
    origin: lens:code-affected-set
---

The diff is test-only: it rewrites the tier4 real-GitHub test of the intake listing to list, judge, record and filter the pinned issue #5, and refreshes two constant comments.
Every change traces to a goal point of the board entry, and the commit message and change description match the diff.
A tier4 run with the operator's token (`GH_TOKEN=$(gh auth token) lym gate test --tier 4 ./internal/beamcli`) fails, and a run without a token only skips, so the green gate on this tree hid the failure.
The `internal/hubissues` tier4 test passes with the token, its `TrustVerdicts` subtest now covering #5.

### [BLOCKING] The record step is refused, so the test fails with a token

**Location:** `internal/beamcli/dobbyintake_realgithub_test.go:77`

**Issue:** The `ImportRequest` gives no `Labels`, so the board falls back to the issue's own labels, and #5 has none on GitHub.
The tier4 run with a token fails at line 80: `ImportIssue(#5) = issue #5 carries no type label the board knows (sketch, bug, enhancement)`
(log `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261204T121257Z-tier4-2446185.log`).
The listing assertions before it pass; the record-and-filter half the board entry asks for never runs, so no passing test pins the recorded-issue filter of `unrecordedOpenIssuesOf`.

### [BLOCKING] The trust helper duplicates another package's and restates production

**Location:** `internal/beamcli/dobbyintake_realgithub_test.go#authoredByOther`

**Issue:** `authoredByOther` matches `untrustedFor` in `internal/hubissues/hubissues_realgithub_test.go:48-54` line for line.
`PATTERN-test-isolation` (`pattern/PATTERN-test-isolation.md:179-181`) says test support used by two or more packages lives in one kit and is never duplicated per package.
The helper also computes the expected verdict with production's `untrusted` formula over the authors `ReadIssue` returns, so empty authors from a broken read would make both sides `true` and pass.
Pinning #5's author as a literal removes both problems with no kit:
the helper goes, and the expected verdict comes from a literal and the token's login.

### [LOW] No Bolt replayer registration before the board write

**Location:** `internal/beamcli/dobbyintake_realgithub_test.go:72`

**Issue:** `boardkit.InstallReplay` documents that a test reaching a Bolt replay or the ended-set rule calls it first, and every sibling board-writing test in `internal/beamcli` does.
In a tier4 run those siblings skip, so nothing registers the replayers for this test's write.

## Rejected

- Tests lens MEDIUM "no passing test pins the recorded-issue filter": the same defect as F1, whose fix closes it.
- Tests lens LOW findings on tautology and on the duplicated helper: folded into F2.
- Affected-set NIT on the `internal/hubissues/hubissues_realgithub_test.go` file header: the header was as accurate before the diff, the test read open issues then too, and the diff does not touch it.
- The exact after-record comparison against `before` less #5 can fail if someone opens or closes an issue on `Knatte18/lym-test` between the two reads, seconds apart; on an operator-held test repository that race is no defect, and the comparison still checks that only #5 dropped.
- The board dir comes from `hubforge.CopyHub` under the test's own temp directory, so recording #5 leaves no state across runs and the test stays parallel-safe.
- `LoadConfig` with `configengine.Dirs{Board: h.BoardDir()}` followed by `cfg.Path = h.BoardDir()` matches `internal/beamcli/dobbyintake_integration_test.go:43-47`.
- The change description's `two-way` door and `beamcli` blast radius fit a diff that changes only test files.
