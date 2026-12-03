```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The decision record has no `Added after Discussion` entries. Its `## Goal` board entry makes one goal point:
- **G1.** The judge guard counts the parent-review ask records that lym itself writes for the judge's own ask as allowed. Answering the ask the judge waits for then never halts the run, and the resume does not halt again on the same files (Seen/Expected, decision-record.md:9-19).

**Per change:**
- **C1. `burlerengine` exports `KeptRecordPath`, `KeptReportPath` and `ReadParentAskCopy`** (parentreview.go:165-173, 275-279). Forced by C2 and C3, so the guard reaches the ask record through its one reader. Traced.
- **C2. `TakeJudgeSnapshot` copies the kept ask record as `asks.json`** (judgesnapshot.go:35-36, 196-199, 219-229). Builds G1: the base the exemption compares against. Traced.
- **C3. `Changes` exempts `judgeAskCopies`** (judgesnapshot.go:312-315, 334, 423-481). Builds G1. Traced, but wider than G1 asks (F1).
- **C4. The `driftengine` doc.go exemption and bound lines** (doc.go:111-117). Forced by C3. Traced.
- **C5. The `TestJudgeSnapshot` fixture `JudgeParent`, the `recordTestAsk` helper and three rows** (judgesnapshot_test.go). Forced by C2 and C3. Traced.

**Per decision:**
- **G1.** Built by C2 and C3, with C1, C4 and C5 forced by them. No decision is left unbuilt.

**Findings**

1. **MEDIUM, scope.** `internal/driftengine/judgesnapshot.go:465`: the exemption admits every drift judge seed, not the judge's own ask.
   - **Evidence.** `judges := strings.HasPrefix(ask.Seed, judgeAskSeedPrefix)` accepts an ask of any judge spawn. The admitted asks include earlier sessions' asks and their report copies (`copies = append(copies, reportRel)`, judgesnapshot.go:472-478).
   - **What G1 licenses.** G1 allows only "the parent-review ask records that lym itself writes for the judge's own ask" (decision-record.md:19). The current session's spawn id is on the open session mark: `SessionMark{... SpawnID: request.SpawnID}`, verify.go:590.
   - **What the diff adds.** A judge session may change an earlier spawn's ask entry, as long as its seed stays the same, and its report copy, and the guard stays silent. That is wider than G1 licenses.
   - **The summary's justification.** "Design decisions" says the spawn id "would add no protection" (summary.md:19). It would protect earlier spawns' asks and report copies.
   - **Fix.** Restrict the changed-or-added test and the report-copy exemption to `judgeAskSeed(<session mark's SpawnID>)`. The alternative is to narrow the doc bound and the summary claim to what the code admits. The first matches G1.

2. **LOW, scope.** `internal/driftengine/judgesnapshot.go:455-460`: G1's resume case stays unbuilt for a session whose snapshot predates this change.
   - **Evidence.** A missing snapshot copy reads as an empty `before`. Any non-judge ask already in the kept record then fails `i >= len(before.Asks) && !judges` (judgesnapshot.go:469). So `asks.json` is still named as changed.
   - **Why it repeats.** A resume compares against that same old snapshot and does not retake it (`settleOpenSession` → `changedSince`, verify.go:637-638). So it halts again.
   - **The affected case.** A session opened before the upgrade whose record already holds a review ask, such as a Discussion-Review ask. G1's Seen case ("`lym loom resume` halted again") is not cleared for such a session.
   - **Fix.** Treat a missing snapshot copy whose `snapshot.json` predates the field as a reason to name a way forward, or document the bound. Alternatively, have the resume retake the copy when it is missing.

Tool calls: none. I created no throwaway repository.
