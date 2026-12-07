```yaml
lens: code-affected-set
outcome: reported
```

Lens restated: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or describes it, and checked whether the diff leaves any of those wrong.

**Per change, the affected set and whether it is covered**

- **`gatecore.ChooseRun` now takes `RunFacts` and adds `RunJoinChangedTree`.**
  - Its only production caller is `startOrJoin` (`internal/gatecli/detachfront.go:628`), which handles both join choices. Covered.
  - Its only test is `TestChooseRun` (`internal/gatecore/detach_test.go:142`), which was updated. Covered.
  - No other package calls it. Covered.
- **`joinable` no longer compares trees, and `joinState.treeChanged` is new.**
  - The caller `startOrJoin` is covered.
  - `TestJoinable` is covered.
  - The fixer's `rewriteTreeIdentity` (`detachfixer.go:331`) still writes `tree.json` after a fixer leaves the tree, so a re-run reads as unchanged. Covered.
  - The runner reads `tree.json` for `withFrontTree` (`detachrun.go:400`) and `readStartTree`. Neither is affected by the join decision. Covered.
  - Package doc `doc.go:878-884`, `:908` and `:933-934` was updated. Covered.
  - `doc.go:976-981` (stray line, and the bound for a card's **Verify:** line after an edit) is still true. Covered.
- **`DecideReplay`, `DecideGoing` and `answerRunGoing` gain the tree-changed signal, the `tree_changed` key and the replay line.**
  - Their tests (`TestDecideReplay`, `TestDecideGoing`, `TestAnswerRunGoing_Envelope`, `TestFrontReplay_DeliveredMark`) and the `goingAnswer` struct in the integration test were updated. Covered.
  - `answerRunGoing` has two callers, `answerGoing` and `lockKey`. Both pass the new argument. Covered.
- **New `--restart` flag on `lym gate test` and `lym gate card-verify` (`gatecore.RestartFlag`).**
  - Help text of both verbs, the flag text and `docs/overview.md:1156` were updated. Covered.
  - Package doc `doc.go:884` names the flag. Covered.
  - The full synopsis of `lym gate test` in package doc `doc.go:13` does not list it. Not covered (finding 1).
  - `testRequest.words()` builds the key from fields and leaves `restart` out, as the doc comment says. Covered.
- **Changed polling behaviour: a poll joins across an edit to the tree.**
  - `pattern/PATTERN-daemon-wakeups.md:200` ("a long gate run goes on in a detached runner the same command joins") is still true. Covered.
  - The stencils that tell agents how to poll say nothing of a result for an older tree: `contracts/stencils/webster/webster-body-implementer.md:145-146`, `contracts/stencils/darn/darn-fragment-make-change.md:16`, `contracts/stencils/weaver/weaver-template-batch.md:139` and `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:7`. None of them said a changed tree supersedes the run, so none is contradicted. They are only incomplete (finding 2).
- **Commit messages.**
  - The `Root-Cause:` trailer on 6c9d6e20a names the defect the diff removes: the join test treating a differing tree identity as unjoinable.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed: the old `TestJoinable` rows and the integration step were changed to assert the new behaviour, not loosened.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings**

1. **LOW, consistency.** `internal/gatecli/doc.go:13`.
   - The full form of `lym gate test` in the package doc lists every flag (`--no-carry`, `--copies N`, `--wait`, …) but not the new `--restart`. The `lym gate card-verify &lt;card id&gt;` line at `doc.go:962` also leaves the flag out.
   - Evidence: `internal/gatecli/doc.go:13`, `:962`, and the flag registration in `internal/gatecli/cli.go`.
2. **LOW, consistency.** `contracts/stencils/webster/webster-body-implementer.md:145-146`, with `darn-fragment-make-change.md:16`, `weaver-template-batch.md:139` and `beam-fragment-board-tidy-upkeep.md:7`.
   - These stencils tell agents to run the same command again after `done: false` and to take its result. After this change, a poll that follows an edit can replay a result for the earlier tree. That result is flagged only by `tree_changed` or a stderr line, and no stencil tells the agent to rerun.
   - The board entry asks only for the answer and the help to say this, so this is LOW.
   - Evidence: the stencil lines quoted above, and `replayedTreeChangedLine` in `internal/gatecli/detachfront.go:555`.

**Tool calls**

1. Grepped the callers of `ChooseRun`, `DecideReplay`, `DecideGoing` and `answerRunGoing`, and the supersede or `--restart` wording in docs, contracts and pattern: the context had only the diff and `detachfront.go`.
2. Grepped `internal/gatecore/doc.go`, the pattern backgrounds and specs for join wording, and read `gatecli/doc.go:965-985`: the context lacked those texts.
3. Grepped `--no-carry` across the repository to find flag inventories and synopses, and the spec polling text: the context lacked them.
4. Grepped for the verb synopses in `doc.go` and `overview.md`: needed to confirm that `--restart` is missing from the full forms.
5. Grepped the `gatecli` tests for assertions of the old supersede-on-change behaviour: the context had only the changed tests.

I created no throwaway repository.
