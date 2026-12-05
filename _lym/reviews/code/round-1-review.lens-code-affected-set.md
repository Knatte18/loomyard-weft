```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, key and behaviour the diff changes, I checked what else calls, reads, asserts or documents it.

**Per change: the affected set and whether the diff covers it**

1. **`landingshed.halt` gains a sibling, `landingHalt`.** Every `LandingStopPrefix` halt site at Parent-Align and Finalize changed, and so did `fixerOutcome.haltRow`. The changed signatures of `githubFailure`, `pushTask` and `parentGuard.stillHeld` reach these callers:
   - `prreview.go` (passes `""`): covered.
   - `finalize_pr.go`: covered.
   - `finalize.go:recheckLock`: covered.
   - The remaining `halt(ctx` sites carry `OwnerHaltPrefix`, `LandHaltPrefix`, a lock-wait reason from `ensure` (no prefix), or are PR-Review or reconcile halts. None of those is a `HandsBack` landing halt, so the set is covered.
2. **`HaltKind`, `TransientHalt` and the `handback.go` header.** They are documented in `landingshed/doc.go` and the file header, and both drivers' `Deps` wire `TransientHalt` (`loomcli/drivewiring.go`, `battencli/drive.go`). Covered.
3. **`OutputPointer.HaltKind` and `Status.HaltKind` (`halt_kind`).**
   - Engine writes in `persistMarked`, `persistHalt`, `Goto`, `Relaunch` and `WriteFailedStop`: covered.
   - `markEntered`, `RecordResumer`, `RecordHaltFacts` and the pause verb leave the state alone, so keeping the kind there is right: covered.
   - `shedrun.FinishCancel`, through `updateStatusIfPresent`, sets the state to cancelled and keeps `halt_kind`: not covered (finding 2).
   - The status schema spec `contracts/specs/loom-status-spec.md` lacks the key: not covered (finding 1).
   - The `shedengine/doc.go` paragraph: covered.
4. **`requireHalt` now needs a non-empty kind.** Its callers are the Parent-Align fixer tests, which run through `landingHalt`. Covered.
5. **New settle action `shedrun.SettleLandingRerun`.** Its readers:
   - `CountAtRow` deliberately leaves it out of `lymSettles`: covered.
   - `loomengine.SettlementEventDraft` and its test: covered.
   - `rerunInVisit`: covered.
   - `reportengine/timingstops.go` `settlerOf` names the go-rule actions it credits to the shed, and the new action is missing from that list: not covered (finding 3).
6. **Driver rule row, `Deps.TransientLandingHalt` and `driveActionLandingRerun`.** `sheddriver/doc.go` (rule list, seam list, re-run paragraph) and `settleStop` are both covered. No stencil or `docs/overview.md` text repeats the old rule "a landing halt: only the orch's resume lifts it", and the overview's autonomy table already renders the `landing-rerun` row (`docs/overview.md:2228`). Covered.
7. **`hubevents.ActorLym`.** `Important` keeps every `ClassLymSettle` event whatever its actor (`hubevents/importance.go`), and the digest prints the actor as text. Covered.
8. **Budget-only prose.**
   - `landingshed/doc.go`: updated.
   - `finalize.go:1212`, `parentalign.go:128` and `verifytree/doc.go:22` speak of the site's own halt, which still takes no rerun, so they stay true. Covered.
9. **`appendToFile` move and ratchet.** `drive.go` shrinks from 1214 to 1208 lines and the entry is lowered to 1208 (`cmd/lym/filelength_test.go:56`). `finalize.go` stays at 1716 lines, its ratchet entry. Covered.
10. **Commit messages and departures.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no check is loosened and no bug is fixed. No PATTERN changes are declared in this directive, so none needed to land. Covered.

**Findings**

1. **LOW, consistency.** `contracts/specs/loom-status-spec.md:46-60`: the status schema gains no `halt_kind` line. The diff adds a Shed-owned status key, set only on a blocked Halt Stuck and cleared by every other write, and the driver reads it (`internal/shedengine/status.go:223-226`). The spec documents the sibling Shed-owned optional keys with this same set/clear contract (`parent_notice` at line 59, `pause_reason` at line 60) but has no entry for the new one. Fix: add a `"halt_kind": ""` line saying it is optional and Shed-owned, carries the producer's named kind of the Halt Stuck that blocked the run, and is cleared by every other write.

2. **LOW, consistency.** `internal/shedrun/intents.go` (`FinishCancel` through `updateStatusIfPresent`, lines 10-50): it moves the run to cancelled but keeps a `halt_kind` left by a blocked landing halt. That contradicts the claim in `internal/shedengine/doc.go:67` and in the commit message of 78c802cb0 that every other status write clears it. Nothing that reads the kind acts on a cancelled run: `landingRerunDue` requires `StateBlocked` (`internal/sheddriver/landingrerun.go:145`). So the result is a stale key, not wrong behaviour. Fix: clear `HaltKind` in `FinishCancel`'s mutate, or narrow the doc's claim to Shed's own writes.

3. **LOW, consistency.** `internal/reportengine/timingstops.go:309`: `settlerOf` credits a stop to the shed when it sees a go-rule `restep` or `verify-retry` settle record. The new go-rule `landing-rerun` record, which is lym settling a landing halt on its own, is not listed. The timing report therefore credits a re-run halt to whatever label moved the run on next, not to the shed. Fix: add `shedrun.SettleLandingRerun` to the go-rule actions that return `SettledByShed`.

No throwaway repositories created.

Tool calls:
- Grep across docs, stencils and Go for budget-only prose, settle-action enumerations, status-key docs and actor docs: the manifest held no reader outside the touched packages.
- Grep of the status spec, `verifytree/doc.go`, `docs/overview.md`, the stencils and other `SettleRestep` readers: to follow the first grep's hits one hop.
- Read of `loom-status-spec.md` 30–80 and `reportengine/timingstops.go` 290–325: to confirm how the schema documents Shed-owned keys and how `settlerOf` reads settle actions.
