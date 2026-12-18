```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each behaviour the diff changes, I list what reads, calls or describes it, and whether the diff leaves that reader correct.

**Change 1: `boundAPIErrorStall` now hands a usage-limited API-error stall to the account switch through `readStallLimit` and `takeAPIErrorLimit`, where before it left the stall standing.**
- `boundAPIErrorStall` doc comment (`apierrorretry.go:209-222`): covered by the diff.
- `retryAPIError` doc comment (`apierrorretry.go:83-109`): covered. It still holds: the APIErrorRetries path is unchanged, and "a turn end the engine's account switch took … neither counted nor re-sent" now also fits this path.
- File header (`apierrorretry.go:1-5`): covered.
- `apiErrorWatch.stallResentAt` comment (`apierrorretry.go:68-73`): not covered, finding F1.
- `apiErrorRetryBackoff` doc (`apierrorretry.go:17-20`): not covered, finding F3.
- Package doc API-error paragraph (`doc.go:293-297`): covered.
- Package doc "# Relaunch under another account" (`doc.go:318-331`): still true. It says "Its usage-limited turn end … is held uncounted", which is generic enough to cover the new path.
- `OutcomeAPIError` doc and `EndedOnAPIErrorStall` (`engine.go:36-47`): still true.
- `docs/overview.md:920-926`: covered.
- `docs/overview.md:615-616`, the account switch description: still true.
- `docs/research/stall-watch-holes.md` preamble and `docs/research/README.md` index entry: both updated in the same change, status stays `acted-on`, body untouched. PATTERN-research-preamble is met.
- Existing tests `apierrorretry_test.go:159,163`: renamed to say "no account switch". `sessionFakeEngine` has no `SwitchAccount` (`fakes_test.go`; only `switchFakeEngine` and others implement `AccountSwitcher`), so the new names are accurate.
- New row in `usagelimitwait_test.go:358`: present. The `limitWaitEngine` doc gains the `signalOnly` sentences.
- Readers outside the package: `sheddriver/tackler.go:364` and `intakeagent/agent.go:188` call `UsageLimitWaitWithin`. They read `RunState.UsageLimitWaits`, which this path now writes through `beginUsageLimitWait`. The record shape is unchanged and they get the extension correctly, so they are covered.
- `websterengine/runlevel.go:821` and `shedtransient` read an `api-error` outcome or death. A stall the switch takes no longer ends `api-error` before the deadline, and both stay correct.

**Change 2: `switchAccountAtLimit` now gets a synthetic `heldTurnEnd` (only `raw` and `offset`) from the API-error watch.**
- Inline comment (`accountrelaunch.go:166-167`): covered.
- `switchAccountAtLimit` doc comment (`accountrelaunch.go:146-152`): not covered, finding F2.
- `heldTurnEnd` type doc (`hold.go:22-23`): it already described more than plain Stops before this diff, since `usageLimited` was called with an API-error `raw`. The diff adds one more such use; folded into F2.
- Callers `wait.go:370` and `apierrorretry.go:278`: consistent.

**Change 3: new watch field `limitRead`.**
- Its comment (`apierrorretry.go:57`): covered.
- Reset at a new API-error turn end (`apierrorretry.go:156`): covered.
- `reseedAfterRelaunch` (`accountrelaunch.go:194`) rebuilds `apiErrorWatch` from zero, so `limitRead` resets there too.
- Wait entry (`wait.go:324`) also rebuilds the watch from zero.

**Repository rules**
- PATTERN-file-length: `apierrorretry.go` is under 400 lines.
- Declared PATTERN changes: the directive declares none.
- Commit trailers: commit `0a40f7e4` carries no `Pattern-Departure:` and no `Loosened-Check:`. The renamed test rows keep their assertions unchanged, so nothing was loosened.
- Stencil wording: the diff changes no stencil.

## Findings

**F1**
- Severity: LOW
- Class: consistency
- Location: `internal/shuttleengine/apierrorretry.go:70`
- Summary: The `stallResentAt` comment still lists what ends a stall and clears its re-send as only "a turn end that is no API error, or a session start" (plus a late API error). `takeAPIErrorLimit` (`apierrorretry.go:284,287`) now also clears it when the account switch takes the limit, so the list is incomplete.
- Evidence: `apierrorretry.go:68-73` against `apierrorretry.go:282-288`.

**F2**
- Severity: LOW
- Class: consistency
- Location: `internal/shuttleengine/accountrelaunch.go:146`
- Summary: The `switchAccountAtLimit` doc comment still says it handles "the usage limit that ended a held turn". The diff adds a caller that passes an API-error stall's turn end, which is no held turn end: the event parser yields none for it. Only the inline comment at :166-167 was updated, so the doc's statement of what it accepts is out of date.
- Evidence: `accountrelaunch.go:146`; `apierrorretry.go:278`.

**F3**
- Severity: NIT
- Class: consistency
- Location: `internal/shuttleengine/apierrorretry.go:19`
- Summary: The `apiErrorRetryBackoff` doc names two roles: the back-off, and the settle for a re-sent turn's new failure. It does not name its new third role, the point at which `boundAPIErrorStall` first reads the usage limit (`apierrorretry.go:227`).
- Evidence: `apierrorretry.go:17-20,227`.

Outside my lens: commit `0a40f7e4` carries no `Root-Cause:` trailer, and the goal asks to fix a bug. That falls under the rubric's "Root cause of a bug fix" bullet, which the handler owns.

Tool calls:
1. grep for "left standing" and "usage-limit stall" wording across `.go` and `.md` files, to find descriptions of the old behaviour that the manifest did not cover.
2. grep for callers of `HoldAtUsageLimit`, `UsageLimitWaitWithin` and `EndedOnAPIErrorStall`, the usage-limit lines of `docs/overview.md`, and `engine.go:35-60`, to find readers outside the package and the outcome docs.
3. `docs/overview.md:608-625`, readers of `UsageLimitWaits` and `usageWait`, and files naming the API-error stall, to check the account-switch docs and readers of the wait record.
4. `doc.go:305-335` and stall mentions in `waitshadow.go`, to check the package doc's usage-limit wait section.
5. grep in `websterengine/runlevel.go` and `shedtransient`, to check outside readers of an API-error stall end.

No throwaway repositories created.
