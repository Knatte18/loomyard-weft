---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, round 1

## Changes

F1 and F2 share `internal/planparser/targetdirs.go`, so they landed in one commit, `5baa2773d`.

- F1: `CardPackages` now builds `writtenTo` beside `removedFrom`, from a new `writtenRefs` helper:
  every target that is neither a Delete nor a Move source, with a Rename contributing its New side.
  A directory drops only when `removedFrom[dir] && !writtenTo[dir] && !holdsGo`.
  `TestCardPackages` gains the row "a package the cards delete from and write a new file into is kept".
  Red-check: with `!writtenTo[td.Dir]` removed from the drop condition, that row failed under `lym gate test --tier 0 ./internal/planparser -- -run TestCardPackages` (`CardPackages() = []; want [{Dir:. Packages:[./internal/redo]}]`).
  The condition was restored, and `git diff` showed only the intended changes.
- F2: the drop now tests `holdsGoFile` in place of `isDir`, and `isDir` is deleted.
  The doc comment on `CardPackages`, the sentence at `internal/gatecli/doc.go:220` and `_lym/landing/summary.md` state the new rule.
  `lym loom validate-description` and `lym loom lint-comments` pass.
- Gate: `lym gate test --guards ./internal/planparser ./internal/gatecli` passed in tier0, vet, guard and tier1.
- `_lym/landing/summary.md` is outside the commit, as a `_lym` record.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal: returned no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
