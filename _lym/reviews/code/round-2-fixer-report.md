---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Commit `7dd34ef58` holds both findings, since they change `internal/fabricengine/cleanuporiginonly.go`, the integration test, `internal/fabriccli/doc.go` and `pattern/PATTERN-fabric-boundary.md` in common.

- **F1, fixed as proposed.**
  - `CleanupBranchFacts.ReviewAuthor` in `internal/fabriccore/cleanup.go`, and a `CleanupEntries` case after `RunHere` that lists the branch as skipped with the reason "kept: a review pair stood here over this name, so the branch on origin is its author's".
  - `setAsideTagReviewed` in `internal/fabricengine/cleanuporiginonly.go` lists the local `set-aside/<slug>/` tags and reads each commit's origin record under that commit's own anchor, with `recordsAnchorAt` and `recordsFilesAt`.
    The anchor read goes beyond the review's `blobAt` with `OriginRecordRel()`, which would miss a record under a non-root anchor and so delete an author's branch.
    A tag with no record or no mark keeps nothing; a failed list, anchor read or unmarshal returns an error.
  - `readOriginOnly` sets `ReviewAuthor` for each branch no run stands at, and an error keeps every origin-only branch under `origin_only_skipped_reason`.
  - `readUnderLock` runs the same read after `runNeedsNow` and sets `orphan.Live` on the mark, or `orphan.ArchiveError` on a failed read.
  - `CleanupRemoteSweepsAWeftBranchOnlyOriginHolds` gains `review-kept`, a branch whose slug has a set-aside tag on a commit with `"review": true`, which must be a skipped entry and stay on origin, and `unmarked-tag`, whose tag commit has no mark and which is swept like `left-on-origin`.
  - The rule is stated in the review-pair section of `pattern/PATTERN-pair-remote.md` with both accepted gaps, in the `PATTERN-fabric-boundary.md` Cleanup bullet, `internal/fabriccli/doc.go`, the `fabric.go` help Long and the `Cleanup` and `CleanupEntries` comments.
- **F2, fixed as proposed.**
  - `runNeed` drops the `!held` guard and skips only the entry equal to the slug.
  - `done-adopted` moved from `swept` to `unlisted` in the integration test, and the comments there and in `runNeed`, `Cleanup`, `doc.go` and the pattern bullet no longer say "a name of no entry".
  - The broken sentence pair in the pattern bullet is repaired as the review asked.

Red-checks, each run through `lym gate test --tier 1 ./internal/fabriccli -- -run TestCommand_CleanupRemoveScenario`:
- `CleanupRemoteSweepsAWeftBranchOnlyOriginHolds`, with the mark read broken by `origin.Review && false`, failed on the `review-kept-weft` entry under both `cleanup --remote` and `cleanup --remote --apply`: it carried no skip and was deleted on origin under `--apply`.
- The same test, with the `runNeed` guard put back as `held ||`, failed on `done-adopted-weft`, which was listed and deleted under `--apply`.
- Both breaks were restored and `git diff` showed neither remaining before the commit.

Gate repair: the verify run failed `TestCLIForm_EveryCommand` since the F1 sentence put the `lym fabric cleanup` Long at 2001 bytes against the cap of 2000.
A later commit drops "still" from that sentence in `internal/fabriccli/fabric.go`, and the test passes through `lym gate test --tier 1 ./cmd/lym`.
My earlier guarded gate did not cover `cmd/lym` as a target, which is why it passed.

Verification: `lym gate test --guards ./internal/fabriccli ./cmd/lym` passed in every tier it ran, and the F1 and F2 packages passed before it.
`lym loom lint-comments` reports ok.

## Self-check

- fix-code-correctness: returned a report, no findings.
- fix-code-consistency: returned a report, no findings.
- fix-proposal, LOW: the `runNeed` suffix loop uses a plain `HasSuffix`, so a held slug such as `my-api` yields to a standing run `api` and its branch gets no entry. Disposition: disputed, every fix worse.
  The omission keeps the branch, which is the safe side, and the review proposed this loop.
  A `-` boundary would stop matching a configured prefix that does not end in a separator, which `BranchPrefix` allows, and so would list and delete another machine's branch (`internal/fabricengine/cleanuporiginonly.go:184`, `internal/fabriccore/cleanup.go:34`).

## Disputed

- Self-check finding of the fix-proposal lens, `every fix worse`: see the Self-check section above.
  Evidence: `internal/fabricengine/cleanuporiginonly.go:184`, `internal/fabriccore/cleanup.go:34`.
  It disputes a fork finding, not a finding of the review.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached me this round.
