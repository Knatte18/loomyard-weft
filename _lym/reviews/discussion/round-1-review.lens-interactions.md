```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked pairs of the record's decisions that act on the same state, then checked each acceptance criterion against the decisions it touches.

**Pairs checked**
- D1 6 s split ↔ D4 flows (one registration per flow start state) ↔ D7 (as few registrations as start states): held.
- D1 6 s bound ↔ D11 (tasks 1 and 2 hold the bound, task 3 makes D1's package calls): broken (F4).
- D1 traced call ↔ D11 (each task states the git processes its own cut removes, before and after): held.
- D2 critical effect kinds ↔ D4 kept flows and D5 stay list: broken for "a landing pushed behind origin" (F1); the other three kinds held.
- D2 step rule and D3 trigger ↔ D6 "the fold cuts no step" plus D6's moves to `internal/loomcore`: broken (F2).
- D6 fold into one test per family ↔ D6's 1 s serial bound and D1's package figure: broken (F3).
- D3 extraction targets ↔ D4's listed extractions (landingshed) and D5's (runpusher): held.
- D3 "no new tier0 fake of a seam" ↔ D4 and D5 moving rules to tier0: held.
- D4 "adds no run" ↔ D7's pair-adding clause: held, since D7 excludes the queue flows.
- D4 per-binary stencil cache ↔ D7 cache in `hubfixture_helper_test.go` `seedStencilCopies`: held.
- D5 split flows ↔ hostwait shared backoff (`HostOf` empty for a local origin, `Gate.Wait` returns at once for an empty host): held (hostwait.go:183-204, 83-86).
- D5 four-pair template ↔ D7's pair-adding rule: held.
- D7 ↔ D9 (tier2 hubs as template copies): held; the tier2 tests already use `CopyHub` or `CopyRegistered`, or `TemplatePairSlug`.
- D7 template copies ↔ D8 cap counting `hubforge` call sites: held.
- D8 cap set in task 3 ↔ tasks 1 and 2 landing first: held.
- D10 ↔ D11 (each task updates the preamble over its parent branch's text, in sequence): held.
- D11 and Auto-mode ("the operator makes" the tasks) ↔ D10 doc edits: held, no board write.
- AC "sixteen queue and index-row tests" ↔ D4's counts and the code: broken (F6).
- AC D6 ↔ D6's 1 s bound: broken (F5).
- Constraints (before figures, no call alone after `ba53a2d4d`) ↔ D1's per-task before and after counts: held.

**Findings**

F1. MEDIUM, consistency.
- Location: `_lym/discussion/decision-record.md` D2 against D4 and D5.
- Summary: D2 says the critical kind "a landing pushed behind origin" keeps one real-git step. No flow of D4 names such a step, and D5's stay list doesn't either. AC D5 checks only the steps D5 names, so the kept step has no criterion.
- Evidence: decision-record D2's third bullet, D4's four flow bullets, D5's second paragraph, AC D5.

F2. MEDIUM, consistency.
- Location: decision-record D6 against D2 and D3.
- Summary: D6 says "the fold cuts no step", but it moves the rules "still tested only through a hub" to `internal/loomcore` "per D3". D3 fires only for "a rule that a cut step held", and its bound covers only cut branches. So D6's moves have no trigger and no stated bound.
  - D2 also applies to every tier1 flow step, so a folded family's redundant steps would go under D2, against "no check is lost".
- Evidence: decision-record D3's first paragraph and its Bound, D6's "The fold cuts no step" and "Rules still tested only through a hub move", D2's first line.

F3. MEDIUM, design.
- Location: decision-record D6.
- Summary: folding each family into one broad test makes the family serial wherever one step calls `t.Setenv`. D6 states no rule that keeps a serial step apart, so the fold works against D6's own 1 s serial bound and lengthens the serial phase that D1's figure adds whole.
  - Pusher family: `TestPusherDeps_BoardPushCommitsTheBoardWrite` sets `BOARD_SKIP_PUSH` and runs serial; `TestPusherCmd_PushNowWakesAndExitsAtAHeldLock` and `TestStartRunPusher` are parallel. A folded test that holds the `t.Setenv` step cannot call `t.Parallel`, so all three would run serially.
  - Hub events and notices family: `TestHubEvents_WritingVerbsRecordOneEventEach` and `TestNoticeSeams_StampTheNoticesTheyPost` are both serial, so their fold is one serial test that adds up both.
- Evidence: internal/loomcli/pusher_integration_test.go:43,152,160; hubevents_integration_test.go:55; notifystamp_integration_test.go:132-135.

F4. MEDIUM, consistency.
- Location: decision-record D1 against D11, and the AC bullet "D1, D4, D5, D6".
- Summary: D1 picks the tests to run alone from "those calls", its three package calls per tier. D11 gives those calls to task 3, yet tasks 1 and 2 must "hold D1's 6 s bound for the flows it writes". No call that finds or measures their flows is defined, so for tasks 1 and 2 the AC's "in those calls" names nothing.
- Evidence: decision-record D1's second paragraph, D11's list items 1 to 3 and its closing paragraph, AC bullet 2.

F5. LOW, consistency.
- Location: decision-record D6 against AC D6 and D1.
- Summary: D6's "No serial top-level test runs longer than 1 s alone" has no measuring command in D1 and is missing from AC D6. Nothing checks it.
- Evidence: decision-record D6's last bullet line, AC D6.

F6. LOW, consistency.
- Location: decision-record D4 and the AC bullet "D2, D3, D4".
- Summary: D4 counts "fourteen `TestFinalizeQueue_*` tests and the two `TestFinalize_IndexRow*` tests", and both D4 and the AC then speak of "sixteen". The package holds 12 `TestFinalizeQueue_*` tests and 2 `TestFinalize_IndexRow*` tests, 14 in all, which is the study's "fourteen". The AC's per-phase mapping is set against tests that don't exist.
- Evidence: grep of `func TestFinalize` across internal/loomcli (12 + 2); study report, internal/loomcli table, row 1.

Tool calls:
1. I grepped the `t.Setenv`, `func Test` and `t.Parallel` lines of the hubevents, pusher, notifystamp and entrylabels test files, plus the hubforge and lymbin calls of the tier2 tests. My context had only per-file `t.Setenv` counts, not which tests are serial, and not how the tier2 tests build hubs.

I created no throwaway repository.
