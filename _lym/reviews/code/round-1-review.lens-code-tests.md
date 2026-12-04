```yaml
lens: code-tests
outcome: reported
```

Task: run the code-tests lens over the test-only diff, checking for each critical behaviour whether a test pins it, and for redundant or tautological tests.

**Per critical behaviour, the test that pins it**

- **The recorded-issue filter in `unrecordedOpenIssuesOf`** (`internal/beamcli/dobbyintake.go:85-101`). If it breaks, intake lists an issue the board already records, and the issue can be taken in twice.
  - The only test of the filter loop is `TestUnrecordedOpenIssuesOf_RealGitHub`, which this diff changes. With a token, that test stops at `ImportIssue(#5)` on line 80 with "issue #5 carries no type label the board knows", so it never reaches the after-record assertion.
  - `internal/boardengine/intake_test.go:288` covers `Board.RecordedIssues`, the map the filter reads. It does not cover the filter loop in beamcli.
  - So no passing test pins this behaviour.
- **The trust verdict carried into `ListedIssue.Untrusted`** (`internal/beamcli/dobbyintake.go:98`). If it breaks, outsider text is not marked.
  - It is pinned by the `slices.Contains(before, wantPinned)` check (`dobbyintake_realgithub_test.go:65`), which ran and passed in the token run.
  - The verdict itself is also pinned over every open issue, #5 included, by `TestRepo_ReadsRealGitHub/TrustVerdicts` (`hubissues_realgithub_test.go:166-170`), which passed.
- **Pull requests left out of the listing.** Pinned by `dobbyintake_realgithub_test.go:68` and by `TestRepo_ReadsRealGitHub` (`hubissues_realgithub_test.go:78-82`). Both passed.

**Findings**

1. MEDIUM, class `design`, `internal/beamcli/dobbyintake_realgithub_test.go:77-94`: no passing test would catch a break in the recorded-issue filter.
   - The diff adds the only check of the filter dropping a recorded issue, but the record step fails before that check runs. The `ImportRequest` is built without the issue's labels, and the board refuses an import with no type label.
   - So a break in the filter loop (`dobbyintake.go:96-99`) fails no test.
   - Evidence: the tier4 run with `GH_TOKEN` set fails at line 80. The production path `inboxIssue` (`internal/boardcli/intake.go:406-421`) carries `issue.Labels`.
   - Fix: pass labels with a known type label (for example `Labels: []string{"enhancement"}`) so the test reaches the filter assertion. The handler owns the failing test itself as a correctness finding.
2. LOW, class `design`, `internal/beamcli/dobbyintake_realgithub_test.go:55,96-104`: the expected verdict is close to tautological.
   - `authoredByOther` applies the same rule as production `untrusted` (`internal/hubissues/hubissues.go` `untrusted`), and it reads the authors from `repo.ReadIssue`, the same reader production uses.
   - If author extraction broke, for example every `Author` came back empty, both sides would compute `true` and the check would still pass.
   - An independent value would be #5's known authors as literals, checked against `pinned.Issue.Author` and `pinned.Comments[0].Author`, with the expected verdict derived from those literals and the login.
3. LOW, class `consistency`, `internal/beamcli/dobbyintake_realgithub_test.go:96-104`: `authoredByOther` repeats `untrustedFor` (`internal/hubissues/hubissues_realgithub_test.go:48-54`) line for line. The behaviour it checks, the verdict on each open issue, is already asserted by `TestRepo_ReadsRealGitHub/TrustVerdicts`.
   - The beamcli check adds coverage only by checking that `unrecordedOpenIssuesOf` passes `Untrusted` through.
   - A literal expected verdict (finding 2) would remove the need for the duplicated helper.

No narrow tests were added: the diff extends one existing broad test.

Tool calls:
- One grep of `*_test.go` for `unrecordedOpenIssues` and `RecordedIssues()`, to find lower-tier coverage of the filter. My context held only the tier4 test and the tier1 deps test.

No throwaway repositories created.
