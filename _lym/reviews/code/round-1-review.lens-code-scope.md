```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the goal points of the board entry under `## Goal`. The record has no `Added after Discussion` entries and the plan has no `### D<n>` decisions.

**Decisions (goal points of the Idea)**
- G1: judge every spawned agent by an estimate of its usage, taken from earlier runs of the same row, recipe and profile.
- G2: admit a launch on an account only when that account's window has room for the estimate before its limit.
- G3: when no account has room, the launch waits as a refused launch does today, so no agent starts work it cannot finish.
- G4: a row with too few earlier runs falls back to today's forecast.

**Per change**
- C1 `internal/shedrun/usagehistory.go`: span history keyed by recipe, profile, row and role, the ten newest kept, the median from three spans on. Traces to G1 and G4. Adding role to the key refines "judge every spawned agent", so it is not unrequested.
- C2 `internal/shedadapters/sessionusage.go`: `UsageRecorder` records spans for sessions that ended done, and `LaunchEstimator` reads the median. Traces to G1.
- C3 `internal/hubgeom/usagegeom.go`, `hubgeom/doc.go`, the `lymdirs` `UsageDirName` comment and `pattern/PATTERN-lym-files.md`: forced by C1. The new cache file needs a path and an entry in the rule document.
- C4 `internal/shuttleengine/accountroom.go` and `run.go`: `SetLaunchEstimate`, the new `ReserveLaunchRoom(spec, expected)` signature, and `waitForAccountRoom` passing the expected time. Traces to G1 and G3.
- C5 wiring in battencli (`drive.go`, `wire.go`), gatecli (`cardfixer.go`) and loomcli (`looparm.go`, `wiring.go`): forced by C2 and C4.
- C6 claudeengine `fitRefusal`, `fitOrder`, `admitAndReserve(expected)` and `ReserveLaunchRoom(expected)`. Traces to G2 and G3: an account without room is ranked among the refusing ones, and with none left the existing launch wait applies.
- C7 `ReserveAccount` passes 0 for the expected time: forced by C6's signature (see F1).
- C8 the `usageLimitPercentage` constant replacing the literal 100 in `weekSpent`: forced by C6, which reuses the bound, and by the repo's named-constant rule.
- C9 `docs/reference/claude-accounts.md` and the `shuttleengine`, `claudeengine` and `shedrun` doc.go files: forced docs for C1, C4 and C6.
- C10 tests (`usagehistory_test.go`, `sessionusage_test.go`, `accountroom_test.go`, `forecast_test.go`, `launchroom_test.go`): forced by C1, C2, C4 and C6.

No change traces to no decision.

**Per decision**
- G1: built by C1, C2 and C4, but only in part (F1).
- G2: built by C6.
- G3: built by C6 and C4.
- G4: built by C1 and C2 (`usageHistoryMinimum`; an unknown time skips `fitOrder`).

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `internal/shuttleengine/claudeengine/accountreserve.go:54`, together with `internal/shuttleengine/claudeengine/launchroom.go:92-95`
- summary: The first agent of every run dobby starts is not judged by its expected session time, though G1 asks to "Judge every spawned agent".
- evidence:
  - The run-start reservation `ReserveAccount`, called from `internal/battencli/accountpick.go:100`, passes `0` as the expected time to `admitAndReserve`.
  - The run's first launch then finds its pending reservation through `holdsPending` and is admitted at once, with no fit check.
  - `_lym/landing/summary.md` (Design decisions) states this as kept behaviour ("still takes the reservation made when its run started, unjudged by its expected time"). No `Added after Discussion` entry licenses the exception.
- fix: Judge the run-start reservation by the expected time of the run's first row and role. Alternatively, have the first launch re-check its pending reservation's account with `fitRefusal` once its time is known, and wait or re-pick when it fails.

Tool calls:
1. grep for `ReserveAccount(` callers and its doc comment: my context lacked the caller that makes the run-start reservation, which F1 rests on.

No throwaway repositories were created.
