```yaml
lens: code-scope
outcome: reported
```

Task: run the code-scope lens, tracing each change in the diff to a goal point and each goal point to a change.

**Per change → decision**
- C1 `smoke_helpers_test.go` (`pusherVerb`, `isPusherCommand`, kill-at-once loop) and `fixtureprocesses_integration_linux_test.go` (rename plus the `APusherAtOnce` row) → goal point "A fixture that runs `lym` verbs ends the hub's `lym loom pusher`…". Traced.
- C2 `parentpush_integration_test.go` (three tests folded into `TestParentPush_FlowOverOneHub`, helpers `prune`, `makeBoardOriginRefusePushes` and `landUnderAnotherCommit` removed) → goal point "`TestParentPush_PlainRunsOnThePrime` and its kin become one flow over a template of three or four pairs". Traced. It copies the four-pair template and adds three beam pairs on top, which stays within "template of three or four pairs".
- C3 `runshub_helper_test.go` (`plainPushRunSlugs` and two start states removed) → forced by C2, since their only users are gone.
- C4 `subjects_integration_test.go` (three merge-setup tests become one) → goal point "the three that repeat one merge setup". Traced.
- C5 `wiring_publish_integration_test.go` (four seam tests become steps), `startpusher_test.go` deleted, `notifystamp_integration_test.go` (two notice tests over one copy, `TestGoDriverDeps_CarryTheConfiguredNetworkWait` moved out, header reordered) → goal point "the seven that copy a hub for one seam check". Partly traced; see finding 1.
- C6 `discussionrecord_integration_test.go` (`resetDiscussionState`, approve and seed rows over one copy each) → goal point "the approve and seed rows with their hub copies". Traced.
- C7 `docs/research/README.md` and the study's preamble outcome lines → forced by PATTERN-research-preamble: a change that acts on a study updates its preamble and index entry.

**Per decision → changes**
- Fixture ends the pusher → C1.
- One parent push flow, with the decision rows left to runpusher → C2 and C3. Whether the decision rows really live in runpusher is code-tests' and the handler's to judge.
- Single-seam tests share hubs → C4, C5 and C6. Six of the "seven" are folded (finding 1).
- Leave the queue and landing flows as they are → no change touches `finalize_queue_*` or `landlocally_*` (diff stat). Honoured.
- Measure: before and after figures in the change description → `_lym/landing/summary.md` lines 66–81 carry a table of two calls a side, with the gate status read before each. Built.
- `Added after Discussion` entries: none in the record.

No change lacks a decision; there is no unrequested scope.

**Findings**

1. severity: LOW; class: scope; location: `internal/loomcli/wiring_publish_integration_test.go:129` (`TestWire_SeamsReadTheHubsConfigAndRecords`) and `notifystamp_integration_test.go:125`.
   The goal asks for "the seven that copy a hub for one seam check" to become steps over a few hubs, but the diff folds six: four wiring seams and two notice tests.
   The change description (`_lym/landing/summary.md:29-34`) and commit 2cd5d981a account for only those six and neither names nor excuses a seventh.
   Evidence:
   - decision record `## Goal` → "The change", third bullet;
   - `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:425` ("the seven that copy a hub for one seam check");
   - the same report at `:386` ("six of them could be steps over one hub"), which shows the source itself is inconsistent on the count.

   Fix: name in the change description which test was the seventh and whether it was folded or deliberately left out (for example, that the study's own count of six was taken). Otherwise fold it.

No throwaway repositories created.

Tool calls:
1. grep of the study report for the single-seam redesign text, to see which tests the goal's "seven" refers to (the study's text was not in context).
2. Read of `report.md:380-429`, for the study's group table and redesign steps 1–4 the goal cites.
3. awk listing of `internal/loomcli` tests that copy `pairHubShape`, to look for an unfolded seventh single-seam test (not in context).
