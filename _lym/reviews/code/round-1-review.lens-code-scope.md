```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points and Added-after-Discussion entries of the decision record.

**Decisions** (from the board entry's `## Goal` and the record's added entries)
- G1, Aim: make the package's tests fast with a rewrite in the style of fabricengine. The tier1 time is 29–39 s and the target is 10 s.
- G2, How: move the package's decisions into code that does no I/O and test them as tier0 table rows.
- G3, How: keep a few broad tests over one shared rig.
- G4, How: keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- G5, How: measure before and after, two runs each, and give both in the change description.
- A1, Added: 8 measurement calls are granted, tier0 ×2 and tier1 ×2 on the base and the same 4 on the final commit.
- A2, Added: 2 more tier1 calls on the final commit are granted, plus 1 spare.

**Per change**
- C1, shared hub templates: `hubtemplates_integration_test.go`, its registrations, and `copyRegistered` replacing per-row `AddPair` in the catchup, catchuppush, dobbyruns, hubslots_integration, leftoverpairs, readopt, teardownpush, notices and arbiterworktree tests. Traces to G3 and G1.
- C2, stamped copies: `stampRunningBuild`, with `copyHub`/`copyRegistered` replacing `hubforge.CopyHub` in every integration file. Traces to G1, since it skips the reconcile walk to save time.
- C3, smaller serial phase: `TestHubCatchUpReads` split out and run in parallel, and `TestWiredStartPusher` moved onto `alphaBetaHub`. Traces to G1.
- C4, `statusRunView`: new `runviewstatus.go`, the trimmed `dobbyreads.go`, new `runviewstatus_test.go`, and five `DobbyRuns` rows removed. Traces to G2, with G4 for the moved rows.
- C5, `HubSlots` leave-out rows at tier0: new `hubslots_test.go` and seven rows removed from the integration test. Traces to G2 and G4.
- C6, `TestCancelCmd_RemoveRefusesFromInsideTheBeam` folded into a `TestVerbs_RunFromABeam` subtest. Traces to G3.
- C7, the change description's measurement table. Traces to G5, A1 and A2.
- No change traces to nothing, and no `Pattern-Departure:` trailer is present in the range.

**Per decision**
- G1: built partly by C1, C2, C3 and C6. The target is not met, and the change description shows no speed-up.
- G2: built by C4 and C5 only. These are one small helper move and one rig substitution; the description says no other decision function was split.
- G3: built by C1 and C6.
- G4: built by C4 and C5, with a gap (finding 3).
- G5: built by C7.
- A1: built by C7. The tier0 "after" runs are on `00a926db4`, not on the final commit `3f2519be7` (finding 4).
- A2: built by C7, with tier1 ×2 on `3f2519be7`.

**Findings**

1. MEDIUM, scope. Location: `internal/battencli` (whole diff); `_lym/landing/summary.md` "Measurements".
   The diff does not make the speed change G1 asks for. The final tier1 runs take 16.13 s and 30.77 s against 14.93 s and 25.20 s before. The 10 s target is unmet, and the summary itself states "these figures show no speed-up, and the 10 s target is not met". Whether to accept this partial result, or send the task back for a deeper rewrite, is the parent's call.
   Evidence: `_lym/discussion/decision-record.md:6,11`; `_lym/landing/summary.md` (measurement table and the last bullet of "Measurements").

2. MEDIUM, scope. Location: `internal/battencli/dobbyreads.go`.
   G2 asks for "the package's decisions" to move into code that does no I/O. The diff moves only `statusRunView`, and the summary's design note says "No production decision function was split beyond `statusRunView`". The `HubSlots` leave-out rules (`dobbyreads.go:170-203`) stay inside the function that does the I/O; the diff reaches them through a temp-dir rig instead of a pure decision function.
   Evidence: `_lym/discussion/decision-record.md:16`; `dobbyreads.go:138-205`; summary "Design decisions".

3. MEDIUM, scope. Location: `internal/battencli/dobbyruns_integration_test.go:148`.
   G4 asks that every behaviour the old tests pinned stays covered. The removed `CoveredByAHold…` row was the only test that pinned `DobbyRuns` reading the pause record at `pausePath` into the view (`dobbyreads.go:373,392`). `pausePath` now names a file no test writes, and `TestStatusRunView` takes a coverage value built in the test, so the read is unpinned. The summary's claim "Every behaviour the removed rows pinned is still asserted" overstates.
   Evidence: diff part 1, lines 495–501 and 533–536; `dobbyreads.go:373,392`.

4. LOW, scope. Location: `_lym/landing/summary.md` measurement table.
   A1 asks for the after runs on the final commit. The tier0 after runs are on `00a926db4`, while the final commit is `3f2519be7`. The summary says the tier0 tests are the same at both commits, and `3f2519be7` touches only `*_integration_test.go` files, so the figures still hold. The table should still carry this as a stated deviation from the grant rather than an unremarked one.
   Evidence: `decision-record.md:28`; `git log` of the range (`3f2519be7` touches catchup, catchuppush, teardownpush and hubtemplates integration files only).

Tool calls: none. The inherited context held every file this lens needed. No throwaway repository was created.
