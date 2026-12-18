```yaml
lens: code-scope
outcome: reported
```

Lens task: map the diff's changes to the goal points of the board entry and report any scope gaps.

**Decisions** (the record has only its `## Goal`, the imported issue #481, with no `Added after Discussion` entries and no rulings):
- **G1**: with the windows near empty, admit sessions on the room left, and an unmeasured rate is no reason to hold them.
- **G2**: leave idle orchs waiting for input out of the count, or count them at their real cost.
- **G3**: name the sessions counted in `lym beam status`, beside the count.

**Per change:**
- **C1: the fallback cap holds only at or above `claude.pacing.fallback_from`.** Covers `forecast.go` `fallbackCapHolds` and its `refusalUntil` condition, plus `pacing.go` (the key constant, `FallbackFrom`, `fallbackFrom`, the `resolvePacing` range check) and the `template.yaml` `fallback_from: 50` default. Traces to G1.
- **C2: the cap refusal names the counted sessions by kind, hub and worktree, running and reserved apart.** Covers `forecast.go`'s `activePlaces`/`reservedPlaces`, `hubName`, `hubNameOfAccountDir`, `placeText`, `placesText` and the extended refusal format. Traces to G3: the text reaches the `next auto:` line through `accountverbs.go:332` NextReason and `battencli/overviewaccounts.go:47`, which does not truncate it.
- **C3: the `reservation.openOn` and `ledgerEntry.activeOn` predicates** (`forecast.go`, `sessionledger.go`). Forced by C2, which needs the same selection as `activeLaunches` and `openReservations` to list places.
- **C4: comments and docs.** Covers `accountreserve.go`, `doc.go`, the `pacing.go` field docs, the `fallback_cap` template comment, `docs/overview.md` and `docs/reference/claude-accounts.md`. Forced by C1 and C2, whose rule they describe.
- **C5: tests.** Covers the NaN row in `config_test.go`, the expected `FallbackFrom: 50`, and the `forecast_test.go` rows (60 % usage, threshold edge, 1 % after reset, named-session refusals, Hub fields on fixtures). Forced by C1 and C2.

No change lacks a trace.

**Per decision:**
- **G1**: built by C1 (with C4 and C5).
- **G2**: no change builds it.
- **G3**: built by C2 (with C3, C4 and C5).

**Findings:**

1. **MEDIUM, scope.** Location: goal point G2, `internal/shuttleengine/claudeengine/sessionledger.go:355` (`activeOn`). No hunk builds G2, the idle-orch ask, and the record holds no `Added after Discussion` entry or ruling that drops it.
   - The change description (`_lym/landing/summary.md`, "Design decisions") says the ask needs no change, because a launch counts only while its last activity lies within `activeSpan`, 10 minutes (`sessionledger.go:24`).
   - That mechanism exists: `launchActivity` (`sessionledger.go:226`) reads the activity stamp, touched only by the run hooks PostToolUse, PreCompact and PostCompact (`settings.go:589-591`), or else the transcript's modification time. An orch idle at `awaiting-input` stops counting after 10 minutes.
   - However, the issue reports that stopping one idle orch did not lower the count, and the diff adds no test that pins an idle launch leaving the count. The claim is the writer's own, and no recorded decision settles it.
   - Fix: defer to the run's parent to rule that the existing `activeSpan` exclusion satisfies G2, or to record its drop. Leave the code as it stands.

Tool calls:
1. `grep launchActivity` in claudeengine: to learn how `LastActivity` is derived, which the manifest lacked and which decides whether idle orchs already drop out of the count.
2. `grep` for the activity-stamp writers across `internal`: to learn which hooks touch the stamp, so it is clear whether an idle session refreshes its activity.

I created no throwaway repositories.
