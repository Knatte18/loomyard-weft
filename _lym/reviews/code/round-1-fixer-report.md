---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed line says an open project's parent is the one the markdown board files show, which is false for an open project under a done one: its own file links Under the done project (upLink in render.go) and the done project's file gives it a section (childProjects), while the projection and the README put it under the root. The parent sentence now names the README alone."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed clause, whose open entries the README shows, is false for an open task or note in a done project, which RenderOrder returns and the README leaves out. The comment now says only the board's render order."
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1 (`6d3f230e6`): removed the case `DonePlainProjectOwnAccountFieldIsNotShown`, the `done-group` fixture entry and the `done` variable from `TestRenderToDisk_ShowsTheAccounts`, and narrowed its doc comment.
  The review left unverified that `TestRenderBoardData/MarkdownBoardFilesListNoDoneEntry` fails without the done filter.
  Red-checked at tier 0: with `!isDone(twl.Task)` removed from `entrySections`, the subtest ran and failed on `README.md`, `project-root.md` and `project-gamma.md`, each listing done entries.
  The filter was restored, and `render.go` has no diff.
  The commit carries a `Loosened-Check` trailer.
- F2 (`9d6884deb`): rewrote the placement sentence of the `BoardView` comment and the `ViewEntry.Section` comment.
  The `Section` comment is as the review proposed.
- F3 (`2f6c59adb`): the `RenderOrder` comment says "the board's render order".
- F4 (`f50f3c9cd`): added the markdown board files to the header of `view_test.go`.
- Self-check follow-ups (`5113f2429`, `98038e575`): the `Owner` comments of `ViewProject` and `ViewEntry`, the `sectionOf` comment and the `kindRank` comment no longer name the README for entries it leaves out.

`lym loom lint-comments` passed, and `lym gate test --guards ./internal/boardengine` passed before each batch of commits.
F1 to F4 touch four separate files, so they were gated together and committed one by one.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW (`sectionOf` comment still says "README section"): fixed.
- fix-code-consistency, LOW (`Owner` field comments name the README): fixed differently.
  The fork held that only the entry's comment is wrong, but a done project is in `Projects` and has no README row, so `ViewProject.Owner` was changed too.
- fix-code-consistency, LOW (`kindRank` comment says "README order"): fixed.

## Disputed

## Deferred

## Rulings
