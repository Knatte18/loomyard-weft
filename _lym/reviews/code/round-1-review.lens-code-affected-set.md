```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change in the diff to the code, tests and docs that use it and checked whether the diff updated them.

**Per change: the affected set, and whether it is covered**

- **`runReplay` gains a `base` parameter** (`internal/fabricengine/replay.go:494`). Covered. Every production caller passes it: `replayWeft` and `replayBolt` pass `""` (replay.go:341, :487) and `realignBolt` passes the base (boltrealign.go:76). The doc comment was updated.
- **`readOriginEnded` gains a `judged` parameter.** Covered. Its one caller, `ReconcileOrigin` at originreconcile.go:384, was updated, and so was its doc.
- **`ActionRecordsReplay` carries `Base`.**
  - Covered: the producer `BoltPullRule` (boltpull.go:128), the runner `replayBoardCheckout` and its doc (runners.go:430–448), and the action-kind doc (pull.go:54).
  - The other producers, the weft pull and hub pull (pull.go:316, :447), never set `Base`, which is right.
  - Not covered: the doc of the `Base` field on `Action` (finding 1).
- **`ReplayFacts.Base` and the `ReplayRule` check for an empty `Ahead`.** Covered. The `FieldReplayAhead` doc and the field doc were updated, and the engine's `readAhead` fills the field.
- **New field `FieldBoltRealign` / `RealignRead` / `Realign` / `RealignErr`.**
  - Covered: the engine registers it (bolt.go:402), `BoltPullVerdict` folds in its error, and the default facts in `boltpull_test` set `RealignRead`.
  - No doc lists the Bolt pull's fields: neither doc.go nor any pattern file names `bolt_sides` or `bolt_ended`, so nothing else goes stale.
- **`BoltLocalCommits`.** Covered. Its consumers, `divergedDetail` (bolt.go:339) and `readEndedCandidates`, were updated.
- **New `BranchFacts.Realign` and the new `JudgeBranch` case.** Covered: the `JudgeBranch` doc, a `TestOriginJudge` row, and the engine's `judgeBranch` fill. `readOriginEnded` consumes the facts.
- **`retryBoltPush` now calls `realignOrReplayBoltOntoUpstream`.**
  - Covered: the doc was updated and `pushclassified.go` stays at its cap of 1098 (cmd/lym/filelength_test.go:40).
  - The lock description in `docs/research/weft-main-push-race.md:71` is still accurate, since the locks did not change.
- **`gitrepo.Repo.FirstParentChain`.** Covered. It is pinned in cmd/lym/gitrepoboundary_test.go, named in the gitrepo doc.go walk sentence, and has an integration test.
- **New fabriccore and fabricengine files.** Covered. The fabriccore doc.go and the fabricengine doc.go lock list were both updated.
- **Repository rules.**
  - PATTERN-single-repo-hub: covered. The tracking ref is `originRefPrefix+branch`, which `refs/lym/heads/*:refs/remotes/origin/*` maps; nothing spells `refs/lym/`.
  - PATTERN-leaf-packages and PATTERN-fabric-core: covered. fabriccore imports only `slices` and `time` and runs no git; `ChainCommit` is duplicated, not imported.
- **Declared PATTERN changes:** the directive declares none.
- **Commit messages and trailers:** no commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none needs one.

**Findings**

1. LOW, consistency. `internal/fabriccore/action.go:232–234`: the doc of `Action.Base` still describes it only as the merge base a by-entry apply reads at. The diff now also sets `Base` on `ActionRecordsReplay`, where it means the last-held tip that a realign counts and replays the local commits from (evidence: boltpull.go:128, runners.go:444, pull.go:54). The field doc should name both uses.

**Tool calls**
- Grep for callers of `runReplay`, `readOriginEnded`, `replayBoltOntoUpstream` and `ActionRecordsReplay`, plus docs naming the Bolt pull fields or `retryBoltPush`: the context held the definitions but not every caller or doc.
- Grep of the `Action.Base` doc in action.go and of the Bolt pull field names in doc.go and pattern/: the context did not hold `Action`'s field docs.

I created no throwaway repositories.
