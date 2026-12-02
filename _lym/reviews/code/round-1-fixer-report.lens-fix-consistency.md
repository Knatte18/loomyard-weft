```yaml
lens: fix-consistency
outcome: reported
```

Findings (fix-consistency):

1. **LOW** — `internal/fabricengine/junction.go`, `unseedLymJunction` doc comment (F7 edit).
   - Dropping the "The split exists so that loop's … synthetic junction slice." sentence left the next sentence behind: "WarpJunctions always returns exactly one entry, so it cannot produce the multi-junction case itself."
   - That sentence only made sense as the reason for the dropped one. It now says nothing a reader can use and refers to a "multi-junction case" the comment no longer mentions.
   - Fix: drop it too.
   - Evidence: the junction.go lines 415-423 in my context show the sentence directly after the removed one.

2. **LOW** — `pattern/PATTERN-single-repo-hub.md` (F2 edit).
   - The one-repository tests are gone, but the file still describes them as live coverage.
   - The first bullet under "The pair lifecycle runs the two-repository paths" says a one-repository hub "adds no lifecycle branch". That is now a claim no engine test holds.
   - The edit removed every "held by" line, so several rules ("The namespace reaches every remote operation", "The clone") have no holder left.
   - This follows from the review's own fix and the Rejected note, so it is a stale-cross-reference observation for the parent to weigh, not a defect of the fix.

3. **No finding** on these checks:
   - The `PATTERN-run-fsm.md` replacements point at tests that exist. `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` and `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` are both in the engine tests.
   - The kept citations `TestAdoptIntegration_SecondCloneTakesOver`, `TestPrimaryWeftBranch`, `TestUpstreamSHA`, `TestRemoteFetchRefspecs`, `TestRefNamespace`, `TestReturnToPreviousTransition` and `TestSettleCodeTip` each resolve to exactly one function.
   - `mustGit` sets `gitkit.FixtureGitEnv+"=1"`, the same form `gitkit.go:26` uses.
   - The summary's 64 matches `builderCallCap = 64`, and the push-row list matches the test's doc comment.
   - No Go or markdown file outside `_lym`, `.lym`, `.scratch` and `docs/benchmarks` or `docs/research` still cites the deleted tests, except the historical measurement reports in `docs/`. Those are dated records, so they are exempt.

Calls made:
1. One Bash call that grepped `FixtureGitEnv` in `gitkit` and counted the definition files of the cited test names. I needed this because my context did not show the marker's value or whether the kept tests exist.
2. In the same call, a repo-wide grep for the deleted test names and "live-state". My context only showed the files the review named.

No throwaway repositories created.
