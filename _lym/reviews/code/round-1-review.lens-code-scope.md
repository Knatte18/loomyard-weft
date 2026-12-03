```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a decision, as the code-scope lens.

**Per decision: the changes that build it**

- **Decided 1** (read the public `Knatte18/lym-test`, assert field and verdict shape rather than fixed contents, create no issue or comment): built by C1 and C3. Both tests call only reads: `ListOpenIssues`, `GetIssue`, `ListIssueComments`, `TokenLogin`, `ReadIssue` and `ReadOpenIssues`. Nothing calls `CommentAndClose`.
- **Decided 2** (token from `GH_TOKEN` or `GITHUB_TOKEN`; without one, run the unauthenticated reads and skip the trust-verdict rows with a reason): built by C1 and C3.
  - C1's `openRealRepo` falls back to `github.NewClient(nil)`, and `TrustVerdicts` skips with a reason.
  - C3 skips the whole test with a reason. Every read in it goes through `ReadOpenIssues`, which calls `TokenLogin` first (`internal/hubissues/hubissues.go`, `ReadOpenIssues`), so the whole test counts as a trust-verdict row.
- **Decided 3** (the hand-written servers stay for the fast tiers): no hunk touches `hubissues_test.go` or boardcli's `fakeInbox`, so this holds.
- **Idea 1** (test the issue reads against real GitHub in `tier4`, `unrecordedOpenIssues`' filter and verdicts included): built by C1 and C3, both at `tiergate.Require(t, 4)`. C2 enables C3. The filter is driven only over an empty listing, which Added 1 allows.
- **Idea 2** (drive dobbyengine's intake cases through `dobbyengine.Run` and delete the `intakeHarness` closures): Added 2 drops it, and no change builds it. That is correct.
- **Added 1** (read PRs #2 and #3 through `GetIssue`, `ListIssueComments` and `ReadIssue`; assert fields, oldest-first comments and verdict shape; check that `ListOpenIssues` drops PR #2; run `unrecordedOpenIssues` over the empty listing; open no issue): built.
  - C1 covers all the reads and asserts that PR #2 is absent from `ListOpenIssues` (`003-internal-hubissues.diff:78-82`).
  - C3 with C2 covers the empty-listing run.
  - C1 also checks `ReadOpenIssues` and `TokenLogin`. Both are issue reads that Idea 1 covers, so that is not extra scope.
- **Added 2** (`intakeHarness` stays): no hunk touches dobbyengine. Holds.

**Per change: the decision it traces to**

- **C1** `internal/hubissues/hubissues_realgithub_test.go` (new): Decided 1, Decided 2, Idea 1 and Added 1.
- **C2** `internal/beamcli/dobbyintake.go`, which splits `unrecordedOpenIssuesOf` out of `unrecordedOpenIssues`: forced by C3, so it traces to Idea 1 and Added 1.
  - `fabricengine.HubRepoURL` returns the recorded `.lym-warp` binding before origin (`internal/fabricengine/codebinding.go:38-46`, `internal/fabriccore/warpbinding.go:120-128`).
  - `hubforge` commits its own binding (`internal/hubforge/template.go:463,478`).
  - So the only way to make the unsplit function read `lym-test` is a hand-written binding record, which `PATTERN-test-stand-ins` forbids.
  - The split changes no behaviour, and the old function still reaches the new one from `main`.
  - Added 1 names `unrecordedOpenIssues`, but the board filter and verdicts it asks to run all live in `unrecordedOpenIssuesOf`. The part left out is URL resolution, which is not a GitHub read, so the change does what the entry asks.
- **C3** `internal/beamcli/dobbyintake_realgithub_test.go` (new): Idea 1 (filter and verdicts) and Added 1 (the empty-listing run).
- **C4** the outcome lines in `docs/research/no-fake-other-modules.md` and `docs/research/README.md`: forced by C1 and C3 under `PATTERN-research-preamble`, which requires a change acting on a study to update its preamble and index entry in the same change. The board entry's Seen section cites this study's rows. Whether the text is accurate, and whether the `mail-board.md` rows also need an update, is the affected-set lens's call.

No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

None. Every change traces to a decision or is forced by one, and every decision is either built or dropped by its added entry.

**Tool calls**

None. My inherited context held the diff, the decision record, the board entry, the binding resolution code and the research-preamble rule.

**Throwaway repositories**

None created.
