---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed table over e.AddStrand needs a cold boot. The boot spawns a real tmux server unless the engine is told one, and the rest of the boot body needs more scripted answers than a tier0 fake carries here. I kept the helper test and stated in its doc comment that no test pins the AddStrandUnless wiring, the fallback the finding names."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposal to fold the probe-sequence test into TestProbeCapability's healthy row was not carried out. TestProbeCapability calls the pure probeCapability with a closure, while the kept test drives probeCapabilityLocked and so pins that the probe's calls go through the engine's multiplexer recorder; folding it would drop that check and no measured cause supports a Loosened-Check line. The other four folds were made as proposed. TestSelectStrandWindowLocked was kept, as the finding allows, because replace_test.go holds no tier0 test of the replace path."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer-report, code round 1

F4 is a `decision`-class finding held by the parent, so it is left out of the dispositions.

## What changed

Commits, in order:

- `26d724fe9` F1 and F3.
  - `TestSharedWindowResizeHook_RealTmux` moved with its `sharedPair` and `grow` closures into the new `internal/reedengine/sharedwindowresize_integration_test.go`, which opens with `//go:build !windows`; its Windows skip is gone.
  - `TestBoot_TmuxConf` has `ParseErrorBootsAppliesNothingAndWarns` back and a two-row `FileEndingTheSessionFailsTheBootAndLeavesNoServer` with the `UntargetedDestroyUnattached` row.
  - `TestBar_ThreeLinesExpandAsAClientRendersThem` has the zoom block back.
  - `TestBindings_KeysAndClicksThroughARealClient` has the Alt+Left step and the lit follow-button checks back (window kept, no recorder run).
  - `TestOwnWindow_RealTmux` has the newest-relaunched-own-window assertion back after Resume.
  - `TestCommand_ColdHub/AddNotUp_SelfHealsAndSucceeds` asserts the Selvage pane is live on the session.
- `7778a365e` F2, F9 and F10.
  - `TestOpenOwnWindowLocked` has no Windows skip; it drops only `@lym_unseen=1` on Windows.
  - It gained `segment` and `group` fields and three rows: a segment agent left unselected, a segment agent that takes the viewer, and a group agent.
  - The overview row carries a segment to pin that an overview window takes no color.
  - `TestMarkOwnWindowLocked` is deleted.
  - `TestRelayoutSharedWindowsLocked` checks a literal hook command per row.
  - The two join tests are one table test, `TestJoinGroupWindowLocked`.
  - `TestDown_ListsEveryWindowsPanesOverACorruptState` is the `SiblingLive` row of `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer`.
- `56070183c` F5: the sibling-liveness window is back to `2*time.Second`, and the remove-and-down loop to three cycles with its doc comment.
- `4b5c18401` F6: `watchdogIntegrationEngine` is split into `newWatchdogIntegrationEngine` and `bootWatchdogIntegrationEngine`.
  `BootSignalWakesBackedOffDiscovery` builds the pair engine before the wait and boots it after `unsignalledCycleAt`.
- `512858f3e`, `a84499849`, `62177a582` F8: the doc comment of the attribution test says it drives the helper alone and that no test pins the `AddStrandUnless` wiring.
- `cc862f925` F11, `992722c8a` F12, `4118f9c96` F13: the stale names and header.
- F7: `_lym/landing/summary.md` is edited in place and not committed, since it lives under `_lym`.
  - The Resume-viewer paragraph is dropped.
  - The tier0 count line reads 190 tier0 tests before and 209 after.
  - The `TestBoot_TmuxConf` server count reads five.
  - Down's listing is named beside its stop decision.
  - A sentence names the one unpinned assertion from F8.
  - A line says the figures predate this round.
  - `lym loom validate-description` reports ok.

## Gate and red-checks

- `lym gate test` tier0 passes for `internal/reedengine` and `internal/reedcli`; `go vet` passes for both; `lym loom lint-comments --base 2e995d350` passes.
- Tier2 passes for the changed tests on the farm, with none skipped:
  - reedengine: `TestBoot_TmuxConf`, `TestBar_ThreeLinesExpand…`, `TestBindings_KeysAndClicks…`, `TestOwnWindow_RealTmux`, `TestSharedWindowResizeHook`;
  - reedcli: `TestCommand_ColdHub`, `TestSmokeTeardown`, `TestWatchdogDaemon`.
- Red-checked at tier0 by breaking the covered code, running the tier, then restoring it (`git diff` of the four production files was empty afterwards):
  - `TestOpenOwnWindowLocked`: the three new rows failed with `@strand_color` renamed and with the group value changed.
  - `TestRelayoutSharedWindowsLocked`: three rows failed with the zoom test of the hook text flipped.
  - `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer/SiblingLive` failed with the kill-session target changed to the bare name.
  - The `TestProbeCapability` call-order check I added was then reverted, so that test is as it was at the base.
- Not red-checked: the restored tier2 assertions (Resume viewer, Alt+Left, lit follow button, zoom, parse error, untargeted destroy-unattached, cold-add Selvage pane) and `TestJoinGroupWindowLocked`'s new refused row.
  The tier2 ones are the base's own assertions put back and passed green; breaking each needs a production change inside the boot, Resume or binding paths.
  The join row is the old `RefusesASilentlyReusedPane` test as a row.

## Self-check

- fix-code-correctness, LOW: the F8 comment stated that no scripted tmux carries a cold boot, which I had not verified. Fixed: the comment now says only that no test pins the wiring.
- fix-code-correctness, LOW: restored tier2 assertions not red-checked. Disclosed above; no code change.
- fix-consistency, LOW: summary said `TestBoot_TmuxConf` went to two servers, now five. Fixed.
- fix-consistency, LOW: summary named only Down's stop decision. Fixed.
- fix-proposal, LOW: summary's "dropped only where a tier0 row pins it" contradicts F8's gap. Fixed with a sentence naming the gap.
- fix-proposal, LOW: summary's reedcli tier2 figures predate this round. Fixed with a sentence saying so; remeasuring needs a quiet machine and is left to the parent's ruling on F4.
- fix-proposal, LOW: F5's restored cycles and window add tier2 time against the target F4 rules on. Noted for the parent; no change, since a trailer needs a measured cause nobody has.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
