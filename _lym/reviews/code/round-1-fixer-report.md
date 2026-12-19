---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause is in both places, plus a self-check addition saying the fall also holds the folded sync test and the dropped success row of the status push test, which the proposed text credited to hub sharing."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Both proposed texts are in; the heading over the figure is now '## Git processes measured' in place of '## To check', since the text is a result and leaves nothing to check."
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F2** (`ded8a8223`, `570c28b4b`): added the `boardengine-broad-flow-tests` clause to the yaml preamble of `docs/research/test-git-call-sources.md` and to its entry in `docs/research/README.md`, with the tier1 fall from 5,382 to 4,799 git processes on `ffe69b6d1`.
  `status: open` and the outcome's `open;` opening are unchanged.
- **F3** (`82b6ba4b3`): the Bolt replay case of `TestReconcileOrigin_EndedRuns` asserts the `repo_advanced` mutation of the Bolt at origin's head.
  The unverified fact holds: the replay records it, from two places, `runReplay` (`internal/fabricengine/replay.go`) and `cherryPickOnto` (`internal/fabricengine/destroy.go`).
  Red check: with only `runReplay`'s record removed the test passed, since the other still recorded it; with both removed it failed, the mutations listing `tag_created` alone.
  In `_lym/landing/summary.md`, the `repo_advanced` bullet now says the Bolt replay case asserts the mutation.
  The `Loosened-Check` trailer on `ffe69b6d1` stands as history; its claim about the replay case is now weaker than what the case asserts.
- **F4** (`_lym/landing/summary.md`, not committed by this round): replaced the source claim in the first paragraph with the study's wording, and replaced the deferred measurement with 4,799 against 5,382 and that the halving is not reached.
- **F5** (`632b81be1`, `d8202fee2`): the done-mark rows of `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` record the backoff delays and assert none, and the doc comment says so.
  The unverified facts hold: the replayed push waits no backoff.
  Red check: with a one-second backoff wait added on the landed verdict in `pushClassified`, both rows failed with `[1s]`.
  `_lym/landing/summary.md` names the empty backoff among what the rows cover.

All temporary breaks were restored and checked with `git diff` before the first commit.
`lym gate test --guards ./internal/boardengine` passed before the commits and again after the self-check edits.
`lym gate test --tier 1 ./internal/boardengine` passed on the tree of the first commits (1406 tests); the only later change to Go code is a doc comment.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, doc comment of the done-mark test omits the backoff: fix as proposed.
- fix-code-consistency, LOW, F2 clause credits the whole fall to three changes: fix as proposed, merged with the fix-proposal finding below.
- fix-proposal, LOW, F2 clause credits the whole fall to three changes: fix as proposed.
- fix-proposal, LOW, F4 result text sits under `## To check`: fix as proposed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
