```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the round-1 diff. For each change, list everything that reads or asserts it and say whether the diff left any of that wrong.

**Per change, the set found and whether it is covered**

1. The comment on `realIssuesOrigin` in `internal/beamcli/dobbyintake_realgithub_test.go:20` changed from "holds no open issue" to "holds open issues and pull requests".
   - Covered: the file header, lines 1-3, still matches.
   - Covered: `docs/sandbox-hub.md` and `tools/sandbox/*.md` name `lym-test` but say nothing about its issues.
   - Covered: `internal/prreview/review_realgithub_test.go:23-31` names only PR #2.
2. The comment on `realOpenPull` changed from "the open pull request" to "an open pull request".
   - Covered: its only readers are this test's own assertion at line 65 and the separate constant at `internal/hubissues/hubissues_realgithub_test.go:26`, whose comment "an open pull request" already agrees.
3. The new constant `realPinnedIssue = 5`.
   - Its only readers are this test. No doc, fixture or other test names #5.
   - Covered.
4. The rewritten doc of `TestUnrecordedOpenIssuesOf_RealGitHub` and its new body.
   - Readers: the commit message and `_lym/landing/summary.md`. Both describe the same steps: list, verdict, record, compare against `before` less #5.
   - Covered for the commit message. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the dropped `len(issues) != 0` assertion is replaced by stronger ones, because the repository changed.
5. The new helper `authoredByOther` in `internal/beamcli/dobbyintake_realgithub_test.go:93-101`.
   - It is a verbatim copy of `untrustedFor` in `internal/hubissues/hubissues_realgithub_test.go:47-54`.
   - Not covered: this breaks `PATTERN-test-isolation`'s Testkit rule (finding 1).
6. The record step `boardengine.ImportRequest` / `ImportIssue` in the same test, lines 69-81.
   - Readers: the production `boardcli.intakeImport` and `inboxIssue` (`internal/boardcli/intake.go:406-461`), and the sibling board-writing tests in `internal/beamcli`.
   - Not fully covered: the sibling tests all call `boardkit.InstallReplay` first and this one does not (finding 2).
   - How the request is built compared with `inboxIssue` (labels, body, comments) is the code-correctness lens's.
7. The constants comment in `internal/hubissues/hubissues_realgithub_test.go:22` changed to "holds pull requests and open issues".
   - Not covered: the file header at line 1 still says the test "reads pull requests of a public repository", but `ReadOpenIssues` there now reads open issue #5 (finding 3).
8. Declared PATTERN changes: the directive declares none, so there is nothing to land.
   - Covered.

**Findings**

1. **BLOCKING · design** — `internal/beamcli/dobbyintake_realgithub_test.go:93-101`, `authoredByOther`.
   - The diff duplicates test support that another package already holds. `authoredByOther` is the same function as `untrustedFor` in `internal/hubissues/hubissues_realgithub_test.go:47-54`, which is the same trust oracle used in two packages.
   - `PATTERN-test-isolation` (`pattern/PATTERN-test-isolation.md:179-181`) says: "Test support used by two or more packages lives in one kit package under `internal/testkit/&lt;kit&gt;/` … It is never duplicated per package."
   - Fix: move the oracle into one kit under `internal/testkit/` and call it from both tests, or write the beamcli check without a second copy of the helper.
2. **LOW · consistency** — `internal/beamcli/dobbyintake_realgithub_test.go:69-81`.
   - The test writes the board through `boardengine.New(cfg).ImportIssue` without calling `boardkit.InstallReplay(t)` first.
   - Every other board-writing test in the package does call it: `dobbyintake_integration_test.go:35`, `create_integration_test.go:29`, `deps_integration_test.go:270` and others.
   - `internal/testkit/boardkit/boardkit.go:25-29` says a test that reaches a Bolt replay or the ended-set rule calls it first. The Bolt commit path reads `runLedger()` (`internal/fabricengine/bolt.go:458`), which returns `ErrReplayerMissing` when nothing is registered (`boltreplay.go:113`).
   - In a tier4 run no other test registers the replayers, because every sibling is skipped by its tier.
   - Not verified: the tier4 run with a token failed earlier, at the type-label refusal on line 80, so I did not see whether this path is reached.
3. **NIT · consistency** — `internal/hubissues/hubissues_realgithub_test.go:1`.
   - The diff changed the constants comment to say the repository holds open issues. The file header still says the test only "reads pull requests of a public repository on real GitHub", but the test's open-issue reads now cover the pinned open issue.
   - Fix: say that the file reads the repository's pull requests and open issues.

**Tool calls**

1. grep for `lym-test` and the changed symbols across `.go`, `.md` and `.yaml` files: to find docs, fixtures and other tests naming the repository or the constants, which the manifest did not cover.
2. Read `internal/prreview/review_realgithub_test.go:15-40`, grep of `docs/sandbox-hub.md` for issue claims, and grep of `PATTERN-test-isolation.md`: to check another reader of `lym-test` PR #2 and the test-isolation rule, whose background the manifest had not read.
3. Read `pattern/PATTERN-test-isolation.md` around the Testkit section: to get the exact rule text for finding 1.
4. grep for `runLedger` and the ended-set code in `fabricengine` and `boardengine`: to judge whether a board write without `InstallReplay` reaches the registered ledger, a hop beyond the manifest.

I created no throwaway repository.
