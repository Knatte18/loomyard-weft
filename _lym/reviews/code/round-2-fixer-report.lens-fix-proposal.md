```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals of F1 (fixed differently) and F2 (fixed as proposed) in the round-2 review.

**Finding 1 — MEDIUM — wiring of the precheck is no longer pinned through `HubSlots`**
- Changed text: `hubslots_test.go`, where the rows `ARunWhoseEntryIsDoneIsLeftOut`, `ARunWhoseEntryIsGoneIsLeftOut`, `APawlRunWithoutItsLandingHoldIsLeftOut` and `ACancelledRunWithItsPairKeptIsLeftOut` were dropped. `dobbyreads.go` calls `slotPrecheckOf` in `HubSlots`.
- The reviewer's fix dropped those temp-dir rows because the pure table covers them. The pure table pins `slotPrecheckOf` only.
- Break it: change `HubSlots` to `if precheck == slotPrecheckNeedsDriverLock {…}` with the `continue` on `slotPrecheckLeavesOut` removed. Every remaining test still passes:
  - The temp-dir rows left are the counted run, the asking dobby's own run, owned elsewhere, and a done run with no held lock.
  - A cancelled, ended or pawl run no longer leaves out, so it is counted wrongly.
  - Nothing at tier0 fails, and the grep of the tier1 `TestHubSlots` (`hubslots_integration_test.go`) shows only a `done` status at line 64, with no cancelled, ended or pawl row.
- This is the gap rubric item 26 names: a merged or dropped narrow test that leaves a case uncaught. It is a wrong count of runs holding a hub slot.
- Mitigation: keep one leave-out row through `HubSlots` for a precheck leave-out, for example the cancelled row. The reviewer's own fix asked to "keep one counting and one leave-out row over the temp-dir prime", and the fixer kept leave-outs that don't go through the precheck.

**Finding 2 — LOW — the summary's line count is a perishable tally**
- Changed text: `_lym/landing/summary.md`, "`dobbyreads.go` has the slot precheck added, so it ends at 985 lines."
- The sentence pins a file length that any later edit falsifies. The prose rule against pinned tallies applies.
- This is minor, because the original sentence pinned a count too.

F2's proposal (three serial templates, comments without counts) holds. `TestNotifyRunParent_CarriesTheRunsAutonomy` calls `t.Setenv` and `noticeHub`, which copies `beamTemplate`, as the review states. I verified this only from the review text, not from the code.

Tool calls: 1. A grep of `internal/battencli/*_test.go` for HubSlots rows covering cancelled or done states. My context held neither the tier1 `TestHubSlots` rows nor the other tests of `HubSlots`.

No throwaway repositories created.
