---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed as proposed but for refsOverlap's third case. The proposed same-file test through planparser.RefFile never fires for a Go member as quarry spells it (unit = package directory, quarry docs/glyph.md section 2), so a path or self glyph now overlaps a member when planparser.RefCovers says the file or package covers it."
  - id: F2
    disposition: fixed-differently
    reason: "The begun batch is kept as proposed, in a separate runplan helper. The proposed fix keeps the refusal only for a missing card, which would let a plan edit run a begun card ahead of an unbuilt card it now depends on, against batcher.Batcher's order promise. That case is refused too, with its own way forward."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: `internal/batcher/dag.go` matches overlapping refs, not only equal ones, and a card with a Delete or Rename group waits for every earlier card.
  Fixed differently in the third overlap case, as the frontmatter says: the proposed `RefFile` equality was not used.
- F2: `runplan.PendingPartitionKeepingBegun` keeps a begun batch first and groups only the other cards;
  `beginBatch` uses it, and the old "was begun over" comparison is gone.
  Fixed differently in what it refuses: besides a missing card, a begun card that now depends on an unbuilt card outside the batch, through the new `batcher.UnmetDependency`.
  The re-entry test changes the fake batcher's size to stand for the regrouping, since that batcher reads no card text.
- F3: the batch stencil runs a Verify line through `lym gate card-verify`.
- F5, F6: change description edits; `lym loom validate-description` passes.
- F7: `internal/weaverengine/doc.go` and the change description say batch numbers still ascend.
- F8: `internal/websterengine/doc.go`, `sequence.go` and `docs/overview.md` no longer promise card order for every batchifier.
- F9: `ParseReport` drops an incomplete reads entry. The commit carries a `Loosened-Check` trailer.
- F10: `JournalEntry` renders each read field on one line.
- F11: shared Uses files now count toward a batch's affinity; the footprint function is renamed `cardFootprint`.
  The existing row on plan order inside a batch lost card 2's Uses, which would otherwise have changed its selection order.
- F12 to F16: the coverage rows and assertions the review names.
  F14 asserts the contiguous cited-decisions section, which excludes a repeated D2.

A comment-only repair followed, after the round's gate found comment lines wrapped inside a sentence in the lines this round added.
Each is now split into whole sentences, with no code change.

`lym gate test` on the changed packages, `planparser`, `stencilstore` and `contracts` passed in tier0 after the last code change.
The `discussionparser` test passed in the earlier run, and nothing there changed since.
No tests were run after the comment-only repair, which was checked with `gofmt` and `go vet` on its packages.
No other tier was run.
The new tests were not run against the unfixed code.

## Self-check

- fix-code-correctness, MEDIUM, kept batch can run ahead of a new dependency: fixed (`batcher.UnmetDependency`).
- fix-consistency, LOW, `KeepsDependenciesInOrder` doc comment: fixed.
- fix-consistency, LOW, implementer spec "forms from the cards that remain": fixed.
- fix-consistency, LOW, `docs/overview.md` "in card order": fixed.
- fix-proposal, MEDIUM, third overlap case misses package-unit members: fixed (`RefCovers`).
- fix-proposal, MEDIUM, kept batch ignores new dependencies: fixed; the same defect as fix-code-correctness's.
- fix-proposal, LOW, `ParseReport` doc overstates: fixed.
- fix-affected-set, LOW, `docs/overview.md` "in card order": fixed; the same as fix-consistency's.
- fix-affected-set, LOW, change description says "The task asked": fixed.

Two remarks the lenses made outside their findings, left unchanged:

- `report.Journal` is still written into `journal.md` as it comes, so its own lines can look like a batch heading.
  F10 covers the reads fields only.
- `internal/batcher/doc.go` says a recorded partition is never regrouped, while Weaver derives the unbuilt cards' batches again on each begin.
  That was so before this round.

## Disputed

None.

## Deferred

None.

## Rulings

None.
