# Card 26 — orchcli-cut

**Edit:**
- `internal/orchcli#`

**After:**
- `22-orchcli-rigs`
- `23-orchcli-rules`
- `24-orchcli-start-flow`
- `25-orchcli-beam-flows`

**Intent:**
Cut `internal/orchcli`'s narrow tests from the redundancy report, one card for the package.

1. Work from the before-cut report card 22 took at `.scratch/test-redundancy-test-cut-cli-misc.md`, before any test of the package was deleted; its stderr line and the package's candidate list are the evidence, and the file is not committed.
   When card 22's command failed or was refused, the card deletes by D5's criteria alone.
2. Delete a listed candidate when D5's Deleted criteria hold: `TestOrchChoices`, `TestStart_Flow`, `TestOrchInBeam`, `TestInstallPushNotifier`, `TestWireCLI_EndDobbyMarksItsEndForTheNextDriver` or a kept table asserts the same outcome over a case that reaches the same branch;
   or it re-checks a lower package's answer: `internal/orchengine`'s config, cycle mode, resume context and start choice (`TestWatch_RecordsTheThresholdsOfTheConfigItLoads`, the cycle-mode half of `TestRefreshAndDistill_RequestTheirOwnMode`, `TestResumeContext_PrintsHookJSONPerPhaseAndFailsWithoutMark`'s re-rendered prompts, the start tests' prompts rebuilt through `orchengine.Render…`), and `internal/orchroute`'s lookups (`TestParentOrchStrand`'s walk, keeping one row of orchcli's own routing);
   or it pins static wording; or it exists for one past finding with no kept break.
   The source-reading tests of `notifierwiring_test.go` are judged the same way.
   Otherwise its case becomes a row of the kept test of its rule; `TestUnderOwnHold`, `TestRunsWindowTitle_WiredFromTheWorktreeTheVerbRunsIn` and `TestLaunchRemoteControlName_UnlistedStrandTakesTheFixedStrandName` keep one wiring row each, their decision cases now rows of `TestOrchChoices` and `TestRunsWindowTitleOf`.
   `TestStart_StarterErrorFailsAndSavesNoState` carries `//testtiming:keep`; it folds only where the target's one keep reason names what it pins (D5).
3. Keep the `tier3` tests of `smoke_cycle_test.go` and `smoke_live_test.go` (D5).
   No test of the package is cited by a `pattern/` background, `PATTERN.md`, a `contracts/` file or `doc.go`.
4. Delete every helper, fixture and export-for-test nothing reads after the cut; no test file outside `harness_test.go` and `rig_integration_test.go` then declares a helper they hold (D3).
5. The change description's `internal/orchcli` list names, per deleted test, those card 25 deleted included, the row or flow holding its rule, or names it as a wording pin, a lower package's answer, or a past finding with no kept break.

`cmd/lym/sandbox_coverage_test.go` names `internal/orchcli`'s smoke test, which stays, so no allowlist reason changes (D8); a comment naming a deleted test or helper is updated.
`cmd/lym#testOnlyCodeAllowed` names `internal/orchcli`'s tests as callers of `boardengine.WriteHold`: `TestUnderOwnHold`'s kept wiring row keeps that call, so the reason stays true.
The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the two tests cards 23 and 24 add.

**ImpactSummary:** Test-only across `internal/orchcli`'s `_test.go` files; production code and the `tier3` smoke tests are untouched.
