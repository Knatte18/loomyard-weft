```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff changes, I named the test that pins it now, or none. The diff edits only tests in `internal/fabricengine`. So the behaviours are the new `Pull` refusal row and every assertion the cuts removed.

**Per behaviour: the test that pins it, or none**

1. **Pull refuses a records store with lost fetch refspecs** (new `Pull` row).
   - Pinned by `codetipsettle_integration_test.go:41-48` (the error text and the unmoved tracking refs).
   - It passed in a tier-1 gate run.
   - What the row no longer checks:
     - That the message names the store's directory (`git -C &lt;sibling&gt;`). This is pinned for Bolt at `boltpullfirst_integration_test.go:674` and for push at `pushclasses_integration_test.go:360`, but for no pull.
     - That `WeftPulled` is false and the records HEAD is unchanged. `TestPullFlow` `NamespaceUnread` and `Verdict_NamespaceFailure` (`pull_test.go:105,170`) hold that rule.
2. **Empty-index rewrite: warp resets with no re-anchor.**
   - Pinned by `TestPullFlow` `EmptyIndexResets` and `EmptyIndexDone` (`pull_test.go:147-148`).
   - No engine test reads an empty index on a real pair; the change description states that drop.
3. **Origin marker change stops the pull with neither side moved.**
   - The way forward is pinned by `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir` (`pull_integration_test.go:560-592`).
   - That neither side moves is pinned by `AnchorStopSkipsWarp` and `Verdict_AnchorStop` (`pull_test.go:112,180`).
4. **A weft whose only local commits replay empty pulls clean, with HEAD at origin's tip.** None (finding 1).
5. **Fast-forward mutation record.**
   - The case where the weft moved is pinned by the seam row's full entries (`parenttips_integration_test.go:605-612`).
   - Nothing pins that a weft left in place has no advance entry; that drop is stated.
6. **A second hub pull reports up to date and records nothing.**
   - The up-to-date read on a real hub is pinned by `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail` (`hubpull_integration_test.go:263`) and `TestPullHub_UnreadableBeamRecordStopsOnlyThatBeam` (`hubpull_integration_test.go:232`).
   - `HubVerdict_` rows hold the verdict.
   - Nothing pins "no mutations"; that drop is stated.
7. **A Bolt replay over a dropped seed commit is restored to the original tip.**
   - Pinned by `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict`, the conflicting-board-commit case (`boltpullfirst_integration_test.go:716-739`): head at the tip, a clean board, no record.
8. **Diverged Bolt pull** (skip, no write, clean board, empty record, one log line, way forward). Still pinned by the kept subtest (`boltpullfirst_integration_test.go:381-414`).
9. **Cherry-pick with no replayer registered.**
   - Only `TestBoltPull_ReplaysAMovedBoardAsOneFlow` covers the cherry-pick, and that runs with replayers registered.
   - `ABoltSeedCommitIsDropped` holds the classification.
   - The empty-registry case is stated as given up.

**Findings**

1. **MEDIUM · design** · `internal/fabricengine/pull_integration_test.go` (deleted subtest "A weft with only commits that replay empty pulls clean", base lines 823-841).
   - What was lost: the deleted subtest committed `same.txt`/`same` on both sides, so the local commit only became empty when replayed onto origin. It pinned that `Pull` then returns nil with `WeftPulled` true and the weft HEAD at origin's tip.
   - Why the named cover misses it: the change description cites `TestRecordsReplay`'s first subtest (`replay_integration_test.go:75-101`). That subtest drops a commit made with `--allow-empty`, which is empty before the replay, and it sits beside a non-empty pick. It never replays a non-empty commit that becomes empty, and never a set where every commit empties, leaving HEAD at upstream.
   - Result: this boundary has no guard at any tier, and the change description does not state the drop.
2. **LOW · design** · `internal/fabricengine/codetipsettle_integration_test.go:30,41-48`.
   - The deleted `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` asserted `"`git -C " + sibling + " config --replace-all remote.origin.fetch"`.
   - The row that replaces it matches only `config --replace-all remote.origin.fetch`. A pull naming the wrong directory would now pass.
   - The core test (`recordslayout_test.go:68`) pins the message's shape for a directory it is given. Nothing checks that the pull passes the records store's directory.
   - No `Loosened-Check:` trailer on the range names this.

**Tool calls**

- Grep of `internal/fabriccore/recordslayout_test.go` and the non-test sources for the refspec message: to see where the directory in the message is pinned, which the manifest did not show.
- `lym gate test --tier 1 ./internal/fabricengine` filtered to the edited tests: to drive the new `Pull` row and the trimmed tests. 46 passed, 0 failed.
- Read of `internal/fabricengine/replay_integration_test.go:68-103`: the change description names it as the cover for the all-empty replay, and the manifest had only its subtest names.
