```yaml
lens: code-affected-set
outcome: reported
```

The diff leaves one member of the affected set wrong: the fabriccore package doc's account of the Bolt pull (one LOW finding below). Every other member is covered.

**Per change, the set found:**

1. **Board write section now commits its own files** (`commitBoardFiles` in `boardCriticalSectionRollingBack`, `boardWriteCommitMessage`).
   - Set: the `Board` type doc and the section doc in `board.go`, and the `boardengine/doc.go` "Concurrency and sync" passage. The diff updates all three, so they are covered.
   - `internal/loomcli/doc.go:315` ("The board's pusher commits and pushes through Board.PusherSync") is still true, because `PusherSync` keeps its commit. Covered.
   - Nothing parses the commit message: the only message literal is "board sync" at `sync.go:142`, and no code reads either message. Covered.
   - The other pusher starters rely on the pusher committing: `heddlecli/cli.go:189`, `cmd/lym/stencilseed.go:62`, `hubreconcile/walk.go:234`, `tendercli/deps.go:163` and `beamcli/dobbydeps.go:564`. The pusher is unchanged, so they are unaffected.
2. **The Bolt pull commits leftover claimed files** (`FieldBoltLeftover`, `BoltPullFacts.Leftover*`, `BoltLeftoverCommitMessage`, the `BoltPullRule`/`BoltPullVerdict` step, `claimedUncommitted`).
   - Set: the docs of `BoltPullRule`, `Pull` and `PullThenCommitWritten` are updated (covered). `boltpull_test.go` gains rows (covered).
   - `internal/fabriccore/doc.go:106-109` describes the Bolt pull flow and was **not updated** (the finding below).
   - `BoltDirtyDetail`, whose way forward is `lym board sync`, still fits, since only non-board files now block a pull. Covered.
   - `ownerplan_test.go:413` checks only how the board turns a skip into its refusal message and is unaffected. Covered.
3. **New `StoreBolt` commit action** (comment in `action.go`, case in `runners.go` `runCommit`).
   - The `ActionCommit` comment is updated (covered).
   - The `runCommit` doc comment (`runners.go`, just above the function) lists the store cases: Slug, Fork, neither, code store. It does not mention the new board-checkout case. That is a minor gap in the same function's doc, folded into finding 2.
   - `Mutations.Append` handles a nil receiver, so the `newRunEnv(nil, nil, rec, reader)` path is safe. Covered.
4. **New `Bolt.UncommittedFiles`.**
   - One caller (`commitBoardFiles`), reached from a main package, so PATTERN-test-only-code holds. Covered.
5. **Repository rules and trailers.**
   - No PATTERN changes are declared, so there is nothing to land.
   - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the only test change at the review base adds `LeftoverRead: true` to the baseline facts, which loosens nothing.
   - The `Root-Cause:` trailer on 24d6279 names the defect the diff removes (no commit in the write section).
   - No stencil changed.

**Findings:**

1. **LOW · consistency** · `internal/fabriccore/doc.go:106-109`
   The package doc says the Bolt pull "fetches with no lock, reads under the push and board write locks, and fast-forwards or replays… It skips a failed fetch, a dirty board and a diverged one."
   - It omits the new step: the pull commits the uncommitted files a registered replayer claims, under the locks, before it reads the sides.
   - Its unqualified "dirty board" is now wrong for a board dirty only with its own files.
   - Fix: add the leftover-commit step, and narrow the skip to a board dirty with files no replayer claims.
   - Evidence: `internal/fabriccore/doc.go:106-109` against the new `BoltPullRule` step in `internal/fabriccore/boltpull.go` (about lines 145-161).
2. **NIT · consistency** · `internal/fabricengine/runners.go` (the `runCommit` doc comment just above the function)
   The doc lists Slug, Fork, neither, and the code store as cases, but not the new case that commits Paths in the board checkout at Path under the caller's write lock and produces the commit.
   - Evidence: the `runCommit` doc and the new `case action.Store == fabriccore.StoreBolt` read in step 1 (around `runners.go:526-562`).

Tool calls:
1. Grep for docs and patterns describing the pusher's commit or "board sync": the manifest held no doc or overview text describing who commits.
2. Read `loomcli/doc.go:305-325`, the dirty wording in the fabricengine and fabriccore `doc.go` files, and `docs/overview.md`: to check the docs that describe the pusher and the Bolt pull.
3. Read `fabriccore/doc.go:104-112`, the Bolt pull wording in `fabricengine/doc.go`, and tests reading uncommitted state: to confirm the stale flow description and find tests asserting dirty boards.
4. Grep for `BoltSkipDirty` in tests, "board sync" in tests, and the fabric patterns: to find assertions the new behaviour could contradict.
5. Read `ownerplan_test.go` around the `BoltSkipDirty` row: to judge whether that test depends on the changed behaviour.
6. Grep for the "board sync" message in production code: to check whether any code parses commit messages.

I created no throwaway repositories.
