```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, I looked for the test that would fail if it broke.

**Each critical behaviour and the test that pins it**

1. **One answerer per question at full, with nothing sent to the orch while it works.** Pinned by `TestModule_AnswersAQuestionAtFull` (internal/autonomyengine/answerer_test.go:83).
2. **An `answer` verdict reaches the asker as the module's reply, with the answer quoted.** Pinned by the same test.
3. **An `escalate` verdict or a passed deadline hands the question to the orch with its reason.** Pinned by the same test.
4. **A level dropped to off sends a queued item to the orch, and an in-flight answer goes to the orch, not the asker.** Pinned by `TestModule_LevelDroppedToOffSendsItemsToTheOrch` (answerer_test.go:153).
5. **A restarted module settles an answerer already in flight**, from the relay record's `answerers` key. This guards against a question left held with no settler. Pinned by none: every test reuses one `Module`.
6. **An answerer whose question is settled, moved or gone, or whose run left the dobby, is stopped and its entry dropped**, so no unsettled original is left behind. Pinned by none.
7. **A chase line naming a question an answerer works on adds no item** (the new `Answerers` branch of `forwardsOriginal`). This prevents the question going to the orch a second time. Pinned by none.
8. **`markHeld` marks answerer-held originals as tended**, so creel's fallback sweep does not move them to the orch while the answerer works. Pinned by none.
9. **A hand-on whose send fails is stored and sent again on the next tick.** Pinned by none.
10. **The `answerer-start` row reads none, none, lym, and none when the level is unread.** Pinned by `TestDecide_ActionRows` (stopclass_test.go:183).
11. **The read-only shell rows deny and allow the right commands, including the /dev/null redirect fix.** Pinned by `TestRows_PatternsDenyAndAllow`, in the `read-only-*` rows.
12. **The edit deny refuses a path other than the output files.** Pinned by `TestStandingDenies_RenderedCommandsGrepThePayload` and its `ReadOnly*` rows.
13. **A read-only launch installs the rows, the deny and the notice.** Pinned by `TestReadOnly_InstallsTheShellRowsTheEditDenyAndTheNotice` and by the manifest tests of both engines.
14. **`RenderRoleFile` deletes stale role files.** Pinned by `TestRenderRoleFile_RendersWhatTheWorktreeHasActive`.

**Findings**

- **F-T1** · MEDIUM · scope · `internal/autonomyengine/answerer_test.go#TestModule_AnswersAQuestionAtFull`
  - Summary: no test covers a module restarted with an answerer in flight, or the drop of an answerer whose question was settled, moved or gone or whose run left the dobby. These paths decide whether a question is left held with nobody to settle it.
  - Evidence: `settleAnswerer` reads `originalStateOf` and the run listing (diff 011, lines 299–318). The only answerer tests are answerer_test.go:83 and :153, and both drive one `Module` instance.
  - Fix: in the same test, build a second module over the same `moduleWorld` while an answerer is recorded, and assert that its tick relays the verdict. Then add a step where `w.listedRuns` no longer holds the run, and assert that the strand stops and the question is settled unanswered.
- **F-T2** · LOW · scope · `internal/autonomyengine/answerer_test.go#TestModule_AnswersAQuestionAtFull`
  - Summary: no test covers the two duplicate-delivery guards: a chase line for a question an answerer holds is ignored, and `markHeld` marks answerer ids as tended.
  - Evidence: module.go:101–110 calls `forwardsOriginal`, and relay.go:316 has the new `Answerers` branch. No test calls `Hand` with a question chase line while an answerer is in flight.
  - Fix: while the answerer works, call `module.Hand` with a chase line naming the question, and assert that the orch receives no line.
- **F-T3** · LOW · consistency · `internal/autonomyengine/item_test.go:830-833`
  - Summary: the rows `QuestionTakenByAnAnswerer`, `StaleRulingNote`, `DraftTask` and `HeldRound` call `stopclass.Decide` straight on rows that `TestDecide_ActionRows` already pins, at stopclass_test.go:147 and 181–183.
  - Evidence: the `disposition` helper returns `stopclass.Decide(action, level, read)` when `item` is nil (item_test.go:861–862). It touches no module code, so these four rows duplicate the stopclass test.
  - Fix: drop the four `action` rows and the nil-item branch of `disposition`. Rows 147 and 181–183 of `TestDecide_ActionRows` hold the same verdicts. The acceptance criterion names those item kinds, so the alternative is to drive each one through the module: `releaseDrafts`, `holdHeldRound`, and a question at full against a fake shuttle.

Tool calls:
- One grep listing the test functions in autonomyengine, stopclass and orchengine, and the stopclass rows for the four actions. My context held the diff but not the full list of test functions in those packages.

I created no throwaway repositories.
