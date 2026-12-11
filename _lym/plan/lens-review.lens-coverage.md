```yaml
lens: coverage
outcome: reported
```

Coverage lens: whether each decision and acceptance criterion has a planned test that would fail if it broke.

**Findings**

1. MEDIUM — Acceptance criterion 1, the gated output-exists/gate-fails case. The criterion asks the tmux-tier test to show that a gated run whose outputs exist while its gate fails is not taken as done, with the failed verdict read from `list`. The plan does not do this end to end. Card 11 step 5 drives `lym loom step` in a pair with no loom run. That run writes no outputs, so the case where outputs exist never arises. The overview's Tests decision and step 5 hand the case to card 2's tier0 `RunKind` row, which uses `fakeBroker`. Evidence: `11-broker-docs-pattern-tmux.md` step 5 and the overview's Tests bullet. The broker's real `list` mapping (card 3) and the host runner's recorded verdict for a gated kind never meet that case in one test.

2. MEDIUM — Acceptance criterion 1, the killed runner. The record names a gated run whose runner is killed before it records a result. Card 11 step 4 kills an ungated `lym shuttle run` runner instead, and hands the gated path to card 2's `RunKind` row over `fakeBroker`. The case the record names, the gated run, is replaced by a nearby one end to end. Evidence: card 11 step 4, which says "The gated path's ended-run failure … is held by card 2's `RunKind` row". The real broker's "runner gone with no result → `Ended`" mapping for a gated kind is never exercised.

3. MEDIUM — Acceptance criterion 1, "Creel's client, posting from the caller, makes no reed read." The criterion places this check in the tmux test. Card 11 step 9 asserts only the receiver and defers the no-read half to card 9's tier1 subtest (`internal/creelcli#TestCreelCLI`, whose `seam.live` fails the test when called). That subtest checks only `seam.live`. A reed read on any other path of the tented client, such as `parentPostRouting` or claim resolution, goes unchecked, and the tmux step's empty `TMUX_TMPDIR` is never asserted unused. Evidence: card 11 step 9; card 9's test bullet.

4. MEDIUM — Added-after-Discussion decision "Tented list, status and remove go through the broker", for `lym orch status` and `stop`. Card 10 routes them through `wireTented` and `brokeredOrchStrands`. It argues they are held by card 2's `TestRunner_Brokered` rows. Those rows test `Runner.StopStrand` and `BrokerReed.Status`, not orchcli's wiring. Nothing tests:
   - the pre-run's choice between `wireCLI` and `wireTented`;
   - `brokeredOrchStrands.Strands`'s `DownPaneDead` mapping that `status`'s `strand_down` reads;
   - `stop` ending the orch strand through the broker.

   `stop` ending the wrong strand, or falling back to in-process reed in a tent, would pass every planned test. Evidence: card 10, which says "The routed verbs forward to card 2's brokered `Status` and `StopStrand`, whose rows `TestRunner_Brokered` holds"; card 11 step 10 drives only reed verbs.

5. LOW — Same added decision, `lym reed list`. Card 10 gives tented `list` its own branch (rows from `Reed.Status`, empty worktree, pane and title fields). Card 11 step 10 drives only `lym reed status` and `remove`. The decision names list first, and the orch stencil and help texts send agents to it. A one-line addition to step 10 would reach it. Evidence: card 10's `listCmd` bullet; card 11 step 10.

6. LOW — Acceptance criterion 1, the cross-slug check (card 11 step 7). The criterion's operand is a process in another slug's pane tree. Step 7 uses "a shell strand of the prime", and `newBrokerHub` records the pair's parent orch strand in the prime. If that prime strand's identity record carries the orch role, D4 lets it list and end the pair's strands, so the step would fail for the right reason. If its role is unstated, the step does not prove the task-scope rule. Evidence: card 11 `newBrokerHub` ("records the pair's parent orch strand") and step 7. Card 11 should name the prime strand's role as a non-orch task role, or use a second pair's strand.

7. LOW — D3's `loom-resume` relaunch. Card 8's `tentedResume` relaunches through `Relaunch(RelaunchLoomResume, name)`. It picks the driver strand from the listing by `loomengine.IsDriverStrand` and task slug. No planned test reaches that branch. Card 3's test covers `Relaunch` reaching the recorder, card 11 drives only `replay`, and card 8's test case covers only the arbiter. A wrong pick would retype loom's composed resume line into the wrong live strand, through the host runner's guarded send. The broker's scope bounds it, so this is not critical. Evidence: card 8, whose test bullet says only "The step, driver-start and resume branches forward to card 2's `RunKind` and `Relaunch`".

Tool calls: none; my context held everything this lens needed.
