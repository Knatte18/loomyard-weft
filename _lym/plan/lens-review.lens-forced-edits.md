```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. For each changed output, signature, file shape or helper move, I looked for callers, comments and registrations that no card lists.

**Findings**

1. **MEDIUM, card 11 (`11-shedengine-outcome-rule`): `rerouteStuck` changes signature with no re-sign arrow, and its comments go stale.**
   - The Intent says "`rerouteStuck` takes the arm and runs the matching reroute effects, with no decision of its own". That adds a parameter to `internal/shedengine#Shed.rerouteStuck`, whose signature today is `func (s *Shed) rerouteStuck(st Status, def ProducerDef, output OutputPointer, startedAt string) (StepResult, error)` (internal/shedengine/reroute.go:47).
   - The `**Edit:**` bullet carries no `->` arrow. Its one caller is internal/shedengine/run.go:425, which the same card edits through `Shed.stepLocked`.
   - The comments that describe the decision inside `rerouteStuck` become false, and no card lists them: the doc comment at reroute.go:42-46 and the file comment at reroute.go:1-2.
   - Fix: add the arrow with the new head, for example `` `internal/shedengine#Shed.rerouteStuck` -> `func (s *Shed) rerouteStuck(st Status, def ProducerDef, output OutputPointer, startedAt string, arm outcomeArm) (StepResult, error)` ``. Have the Intent update those two comments.

2. **LOW, card 17 (`17-shedverbs-rig`): a header comment goes false after the move.**
   - internal/shedverbs/loopwait_test.go:2 reads "…started by a fake Spawn" and names "the fake runner of loop_test.go".
   - Card 17 moves `loopFixture`, `fakeChild` and the script builders into internal/shedverbs/testsupport_test.go, so the comment points at the wrong file.
   - Card 23's D8 grep looks only for deleted names, so it never catches a moved one. Add the comment to card 17.

3. **LOW, card 6 (`06-shedrecipe-rig`): a forced comment edit lands three cards late.**
   - The comment at internal/shedrecipe/entries_batten_test.go:19-20 says `newTestEnvWithSeedChild` stays local instead of moving into fixture_test.go. Card 6 moves that helper, which makes the comment false.
   - Only card 9 fixes it. The edit belongs on card 6, which falsifies it.

4. **LOW, card 7 (`07-shedrecipe-construction-table`): a forced comment edit lands two cards late.**
   - Card 7 deletes `internal/shedrecipe#TestEveryEntry_RejectsUnknownConfigKey`.
   - internal/shedrecipe/entries_samplersession_test.go:12 still says "covered by TestEveryEntry_RejectsUnknownConfigKey", and only card 9 updates it. The edit belongs on card 7, naming `TestEveryEntry_Construction`.

5. **LOW, cards 33 and 35 (`33-shedadapters-cap-rules`, `35-shedadapters-entry-rules`): no line source for `bouncer.go`.**
   - The ratchet is exact. cmd/lym/filelength_test.go:83-85 fails a listed file that is longer than its entry, and also one that is shorter.
   - The staged ask, act and ask-again loops add lines to `settleUnconverged`, `settleUndecided`, `softCapRule`, `settledEntry` and `judgeCall`. Both cards still say `bouncer.go` "ends no longer than before".
   - Neither card names where the removed lines come from, such as the inline conditions that leave. The writer has to find out while the card runs. State the source, or the expected net change per card.

6. **LOW, outside my lens, card 36 (`36-shedadapters-producer-rules`): the fix half has no fork-count fact.**
   - `decideHalf`'s facts include "whether an earlier attempt failed to fork" for both halves.
   - `forkMismatchError` is called only in internal/shedadapters/burlerreview.go:481 and :502. internal/shedadapters/burlerfix.go:448-454 has only the "two consecutive died/timeout" ending.
   - One shared `halfFacts` should state that the fork-count branch is the review half's alone, or the fix half's rows will assert a branch that doesn't exist.

**Tool calls**
- 1: `lym quarry resolve` on 25 glyphs, piped to jq. The jq printed nothing; the call was retried as call 2.
- 2: the same resolve, printing statuses, plus the package clauses of raddlefile_test.go, raddlecheck_test.go and discussionwrite_test.go and the `committedRound` type. I needed to confirm the glyph statuses and the package of each handle. All of those glyphs resolved except `internal/loomshed#newRaddleFileFixture`, an unlisted check; the card's spelling, `internal/loomshed_test#newRaddleFileFixture`, resolved.
- 3: grep across the repo for comments naming the tests the cards delete, the doc comment of `runHelperRole`, and the callers of `rerouteStuck`. These are the comments and callers outside the explored spans.
- 4: grep of burlerreview.go and burlerfix.go for the spawn-loop endings and of shedverbs' test comments. I needed card 36's mapping and the comments about the moved loop fixture.
- 5: grep of the six packages' doc.go files for file and test names, and of filelength_test.go for the ratchet rule. I needed to know whether the docs list files the cards add, and whether the ratchet is exact.
- 6: `lym quarry resolve` over every glyph the cards list. The output was filtered for not-found and ambiguous answers, and nothing matched. My grep pattern may not have matched quarry's JSON shape, so that pass is not conclusive.
