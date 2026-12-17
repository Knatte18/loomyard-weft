---
round: 2
focus:
  - "internal/landingshed/straylymdirs.go, strayLymStop: does the check decide from what actually lands? Trace a root _lym or .lym path that is committed and then removed without committing, one deleted by the branch but left untracked or ignored in the worktree, and one already tracked at the branch point and only modified. Check the halt message and its way forward in each case, along with any seam it uses in internal/landingshed/deps.go and internal/loomcli/landingdeps.go and the rows of TestFinalize_LymDirsOutsideTheAnchor in internal/landingshed/autorun_test.go."
  - "internal/shellguard/straylymdirs.go, strayLymDirsPattern: which writes into the root _lym or .lym directory pass, and which reads are denied? Try trailing redirects and comments, quoted destinations with spaces, flag clusters ending in t, git mv, truncate with a reference file and one-argument ln or rsync. Check that the doc comment and the rows of TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go agree with the pattern."
  - "The lym-dir-outside-anchor row's steer and notice in internal/shellguard/straylymdirs.go embed the root and anchor paths. What happens when either path holds a single quote, a double quote or a backslash, through internal/shellguard/rows.go, withStrayLymDirs in internal/shuttleengine/config.go and the rendering in internal/shuttleengine/claudeengine/settings.go?"
  - "docs/overview.md, the Finalize passage and the Codex passage on conditional shell guard rows: do they describe the lym directory landing halt and the lym-dir-outside-anchor row as the code behaves?"
---

Each entry names a place and a question for a fresh review of the diff `ce423aa8ff9a56197efb05e274f770c813661e58..HEAD`.
