```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points and added decisions it serves (code-scope lens).

**Decisions (board entry `## Goal` plus the added entries)**
- G1: Make `internal/loomcli` fast: tier1 target 15 s, tier2 target 30 s. Verb decisions move to a package that does no I/O and are tested at tier0. A few broad flow tests share one wired hub.
- G2: Do the fabricengine-style rewrite that the remeasure report ranks.
- G3: Move the decisions into code that does no I/O and test them as tier0 table rows.
- G4: Keep a few broad tests over one shared rig for what only a live rig shows.
- G5: Keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- G6: Measure before and after, two runs each, and give the figures in the change description.
- A1 (added): the parent granted 10 measurement calls.
- A2 (added): the parent granted up to 8 fix-up gate calls.

**Changes and what they trace to**
- C1, new `internal/loomcore` package: `beammembers`, `disagreeingseed`, `heldrecords`, `peerrecipe`, `replacedrecord`, `storedrecord`, with tier0 tests. The loomcli callers now use it (`peers.go`, `projectrecord.go`, `sharedbootstrap.go`, `landingdeps.go`, `driftwiring.go`). Traces to G1, G2, G3.
- C2, moving `decisionReceivers` from `decision.go` to `projectrecord.go`: forced by C1.
- C3, `docs/overview.md` entry for loomcore: forced by C1.
- C4, landingshed pure decisions (`outcomeFacts`/`decideQueueAction`, `leadFacts`/`decideLead`, `chainFacts`, `stepAfterBisection`, `markRecords`, `HeadAheadWording`) with tier0 tables, plus new judge rows: traces to G3 and G5. The goal names loomcli, but these are the decisions the deleted loomcli Finalize tests pinned, so they serve G5's cheapest tier.
- C5, runpusher pure decisions (`decideParentPush`, `parentOwnedRefusal`, `ownerBlocker`, `settleLandingOwedElsewhere`, `dropLanding`, `droppedRefusal` signature) with tier0 tests: traces to G3 and G5, same reasoning as C4.
- C6, tier1 flow folds onto one hub per flow: finalize queue (batch, bisect, landing, single-run, failure), parent push, local landing, ahead-await, parked goto, recapture, record history, drift dir, landing-deps seams, decision add, pre-bootstrap and bad-reed verbs run in process. Traces to G4 and G1.
- C7, one tier2 hub and tmux server for the scenarios (`TestSmokeProviderlessHubFlows`, the `run*` scenario functions, the teardown split, `providerlessPairsRegistration`), with the parked reed-down folded into parked resume. Traces to G1 and G4.
- C8, tests moved from tier2 to tier1 (`resumerefusal_integration_test.go`, `bootstrapheal_integration_test.go`): traces to G5.
- C9, tier0 fixture speedups (`seedStencilCopies`, folded wiring, darn, rownotice and discussion tables, bare Location in `TestDarnDeps_LatestOutcomeNamesTheRowsFindingsFile`, `t.Parallel` added in `TestWire_FrictionDirFillsBurlerAndWebster`): traces to G1.
- C10, the fix in 2f48ed762 and the test fix in 109b1c82a: forced by C1 and C6, since they correct earlier commits in the same range.
- C11, the measurement table in `_lym/landing/summary.md`: traces to G6, A1 and A2.
- No change lacks a trace, and no `Pattern-Departure:` trailer was needed.

**Coverage of each decision**
- G1: partly built by C1, C6, C7 and C9. The time targets are not met (finding 1). Tier1 still copies one hub per flow rather than sharing one rig across flows.
- G2: built by C1, C4 and C5.
- G3: built by C1, C4 and C5.
- G4: built by C6 and C7.
- G5: partly built by C4, C5, C8 and the new judge rows. Several pinned behaviours lost their live cover (finding 2).
- G6: built by C11, with two runs each for tier1 and tier2, which A1 allows.
- A1 and A2: these grant permission only and need no diff artifact. C11 is consistent with them.

**Findings**

1. MEDIUM, class decision. Location: `_lym/landing/summary.md` "Times" section. The goal's targets of 15 s at tier1 and 30 s at tier2 are not met: after-figures are 30.9 s and 49.3 s at tier1, 53.2 s and 47.6 s at tier2. The summary says so without any recorded parent acceptance. Evidence: `summary.md:56-65`; `decision-record.md:6`. Fix: leave the code as it stands and defer to the parent, who accepts the result or files the remaining speed work as a board note.

2. MEDIUM, class scope. Location: `internal/loomcli` folded tests. G5 says to keep every behaviour the old tests pinned covered at the cheapest tier that can show it. Several live-only behaviours were dropped with no test at any tier and no `Loosened-Check` trailer:
   - the real-hub wiring of the batch leave-out member facts, from the deleted `TestFinalizeQueue_LeavesOutAMember` and `ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt` (diff 009 lines 10-215, 006 lines 792-827);
   - a leader with a fixer change getting the failed outcome before its fix review (`ARunWithAFixerChangeLeadsNoBatch`, 006 lines 555-573);
   - the start and resume of a re-seeded arras run at tier2 (`smoke_recordseedresume_test.go`, 017 lines 689-760);
   - `shed step` bringing reed up for both driver seeds (016 lines 100-171, 523-526);
   - the live push refusal for a landing commit removed from the parent (`ALandingCommitRemovedFromTheParentIsNotPushed`, 014 lines 17-31).
   The landingshed member rows pin only the pure decisions, which tested at base too (`finalize_batch_test.go:21-191`). Fix: restore each dropped behaviour as a step in the existing flow test that holds its fixture, or add a `Loosened-Check` trailer naming it with a measured cause.

I made no tool calls and created no throwaway repositories.
