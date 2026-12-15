---
round: 1
focus:
  - "internal/planparser/targetdirs.go removedRefs: does CardCovers return exactly the Delete refs and a Rename's old side, so the CardPackages doc comment (Delete, Move, Rename old side) matches what the code collects? Check CardCovers and whether Rename is covered."
  - "internal/planparser/targetdirs.go CardPackages: removedFrom is built from targetDir(plan, ref) over all cards, while the drop test runs per CardTargetDirs entry. Does a directory that a card removed and a later card re-creates with files stay kept, and does a ref that targetDir rejects get skipped correctly?"
  - "internal/planparser/targetdirs.go isDir: does a directory that is gone but whose path is now a file, or a stat error other than not-exist, change which packages are kept or dropped? Compare with how holdsGoFile treats the same errors."
  - "internal/planparser/cardpackages_test.go: do the two new cases test what their names say (delete plus move emptying a directory; move out of a directory that stays), and is there a case for a Rename's old side or for a nested module that the doc comment promises? Check that no case duplicates an existing one."
  - "internal/gatecli/doc.go and the CardPackages comment: do the new sentences agree with each other and with the repository's comment conventions (one sentence per line, wording such as 'gone from worktree')? Does any other doc or stencil describing --card package selection need the same sentence?"
  - "Scope against the answer key: the record asks only to leave out a package whose directory the card removed. Does the diff go beyond that, or miss another caller that builds a card's package list from the card's files?"
---

Seed pass: the diff is small (three files). The foci above point at the new removed-directory logic, its doc-comment accuracy, test coverage, and call-site scope.
