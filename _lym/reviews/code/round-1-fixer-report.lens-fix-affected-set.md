```yaml
lens: fix-affected-set
outcome: reported
```

Task: checked whether the F1–F4 fixes cover every member of the sets those findings rest on.

**Unchecked findings:** none. I checked F1 by comparing base and changed assertions, and F2 against the `lastWriteCommitFiles` sites in context. F3 and F4 each have one site, and I saw no other member.

**Findings**

All concern F1's set: base assertions removed or narrowed with neither an equally strict holder nor a `Loosened-Check:` trailer. The fix recorded only the checks the review named, while commit `a5876c147` says "The trailers record the checks that the move to broad flows removed."

1. **MEDIUM**, `a5876c147` trailers / `TestEnsure_StaleWalk`: the check that the hub-wide commit sits on top of the pulled upstream commit is gone.
   - Base `TestEnsure_StaleBuildReconcilesTheBoardAndKeepsNewerKeys` required `log -2 --format=%s` to contain `fixture: upstream moves`.
   - The new flow only does `os.Stat(moved-upstream.txt)`, which also passes if the upstream commit arrives above or merged around the reconcile commit. No trailer records this.

2. **MEDIUM**, same trailers / `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`, broken-heddle-store step: base row `heddle store that does not load` also required `heddleengine.RenderOverview(board)` to still return an error after the walk ("want the broken heddle.json to still fail"). The new step checks only the commit's files, the overview bytes and the config dir. Nothing now catches a walk that rewrites or repairs `heddle.json`, and no trailer records this. Restoring the check is cheap.

3. **LOW**, trailers / the same test, current-overview step: base row `overview already current` required `RenderOverview` to return `(false, nil)` after that walk. The new test makes that call only after the carry walk, before this step. The step still checks that the overview is not committed. The whole-status trailer covers the narrowed status, not this call.

4. **LOW**, trailers / `TestEnsure_StaleWalk`, current-stamp step: base `TestEnsure_CurrentStampLeavesConfigAlone` also required the prime records commit count to be unchanged. The new step checks only board syncs and board commits. No trailer records this.

5. **LOW**, trailers / former `TestEnsure_Reinterpretation` rows:
   - The flagged-value, unposted-mail and notifier-error rows required exactly one mailed line (`len(mailed) != 1` failed). `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime` and the account-letters test now use `assertMailed`, a substring check, so a duplicated flag notice passes.
   - The no-installed-notifier row required the whole board to be clean (`assertClean(board)`). `TestEnsure_WithoutANotifierOrAWorkingSeam` uses `assertConfigDirClean`.
   - The failed-walk-then-retry case also ended with `assertClean(board)`, now `assertConfigDirClean`. The porcelain trailer names only `TestEnsure_HubWideWalkRendersAndCommitsTheHeddleOverview`.
   - None of these narrowings has a trailer.

6. **LOW**, trailers / `TestEnsure_MovesTheHubsBeamSettingsIntoThePrime`: base `TestEnsure_KeepsAMovedBeamSettingInTheBoardUntilThePrimesUpstreamHoldsIt` required no new prime records commit at all after the post-push walk. The new flow only counts commits with the move subject, so any other prime commit passes. No trailer records this.

**Tool calls**
- One grep of `accountletters_integration_test.go` for the clean and mail assertions: my context held only that file's diff, which did not show its board cleanliness check (it is config-dir only, line 183).

No throwaway repositories created.
