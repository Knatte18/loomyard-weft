---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Took option (a): an unwire keeps a never-committed structural name's exclude line while any entry stands at it in a sibling. The fix key also asks for an assertion that verifytree.DirtyPaths lists nothing with the line stripped, which belongs to option (b): under (a) a hand-stripped line is still listed. The regression is pinned on the sibling unwire instead."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1** (`d0ed4f77c`, `084870ba4`): `namesWiredInSiblingWorktrees` counts any entry at a sibling's `.lym`, a real directory included, as needing the exclude line.
  Read for the fix key's unverified fact: `seedLymJunction` and `adoptDotLymContent` in `internal/fabricengine/junction.go` adopt a real warp `.lym`, so that shape is legitimate.
  `SiblingFacts.Linked` is renamed to `Needed`, and the docs that described it are updated.
  A `.lym` line removed by hand still halts a later gate.
- **F2** (`28eaac937`, `39b0c04c1`): Preflight still refuses lym's other untracked links, and the reason names them and the exclude lines to add.
  `wayForward` drops the commit-or-stash step when the reason names only those links.
  The reason names the lines themselves, not a fabric verb: I did not establish which verb re-seeds them.
  The first commit skipped the links, which the self-check showed only moves the halt to a later gate; the second replaces that.
  `_lym/landing/summary.md` is updated and validates.
- **F3** (`28eaac937`): the test restores the exclude file in `t.Cleanup`.

## Red checks

Each was run through `lym gate test` with the covered code broken, then restored.

- The prime status assertion in `TestCommand_PushAndSyncFlow/PushAndUnwireATaskPair` failed with `?? .lym/`.
- The refusal assertion in `TestHub` and `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor` failed with the generic `uncommitted code changes` reason.
- `TestWayForward/WorktreeCleanOnlyLinks` failed with the commit-or-stash way forward.
- `TestCleanReason/LinksJoinLastWithTheirExcludeLines` failed with the links clause missing.
- F3 adds no assertion.

## Gate

- `lym gate test --guards` passed over the changed packages.
- The extra tier1 run over `fabricengine`, `fabriccli`, `preflight` and `preflightshed` passed every test (517 of 517) and exited 1 on a budget finding for `preflightshed` (225 processes and git calls against a baseline of 168).
  The finding says this branch lacks `fcd6bd9fec3426b0505981e9c27a38a33468be95`, the parent landing that set that baseline.
  Its way forward is to merge the parent branch and re-run.
  I did not merge: that is outside this round's write surface.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `internal/preflight/doc.go` not updated for F2: fixed (`39b0c04c1`).
- fix-code-consistency, LOW, `ExcludeLinesToStrip` doc and its test comment stale after F1: fixed (`084870ba4`).
- fix-proposal, MEDIUM, skipping the links in `Clean` moves the halt to a later gate: fixed as proposed, refusing at Preflight and naming the missing lines (`39b0c04c1`).
- fix-proposal, LOW, git-quoted paths escape the link match: disputed, premise false.
  `worktreeDirty` (`internal/fabricengine/dirtiness.go:30`) builds its listing from `Repo.Status`, which reads `status --porcelain -z` (`internal/gitrepo/statusreads.go:64`), and `StatusEntry.String` (`internal/gitrepo/statusreads.go:53`) writes the path verbatim.

## Disputed

None among the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
