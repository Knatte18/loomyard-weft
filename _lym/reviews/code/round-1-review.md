---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planparser/targetdirs.go#CardPackages
    summary: The new drop also removes an absent directory where the cards place a Create, Edit, Extends or Rename-new target, so a card or batch that removed files from a directory and then failed to write its planned file there now passes the card gate where it failed before; this contradicts the change description's design decision.
    fix: "In `CardPackages` (internal/planparser/targetdirs.go), build a second set `writtenTo` beside `removedFrom` over the same cards: for each target group whose type is neither `CardTypeDelete` nor `CardTypeMove`, map each ref (for `CardTypeRename`, each pair's `New`) through `targetDir` and mark its dir. Change the drop condition to `removedFrom[td.Dir] && !writtenTo[td.Dir] && <directory absent>`, so only a directory whose targets in the cards are all removals (Delete ref, Move source, Rename old side) drops. Update the `CardPackages` doc comment sentence at targetdirs.go:91 to say the directory drops when every target the cards place in it is a removal and it is gone. Add one row to `TestCardPackages` in internal/planparser/cardpackages_test.go: one card with a Delete of `internal/redo/old.go` and a `CardTypeCreate` group naming `internal/redo/new.go`, the directory absent from the fixture, wanting `[{Dir: \".\", Packages: [\"./internal/redo\"]}]`. Unverified: that the row fails on the current code, which the code reading at targetdirs.go:101-114 predicts."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planparser/targetdirs.go#isDir
    summary: The drop tests only that the directory is absent, so a package whose Go files the cards all removed but whose directory stays, holding testdata or a non-Go file, still reaches go test and fails with no Go files, the same failure the task removes; isDir also reads any stat error or a file at the path as gone.
    fix: "In `CardPackages`, replace `!isDir(dirPath)` in the drop condition at internal/planparser/targetdirs.go:114 with `!holdsGoFile(dirPath)`, and delete `isDir` (targetdirs.go:164-168), its only caller gone. Reword the doc comment at targetdirs.go:91 from 'it is gone from worktree' to 'it directly holds no .go file in worktree', the sentence at internal/gatecli/doc.go:220 to match, and the summary's sentence at _lym/landing/summary.md:8 and its first design decision likewise. The existing row 'a package the cards move out of is kept while its directory stays' keeps passing, since internal/disk/disk.go is in the fixture."
---

### [MEDIUM] The removed-directory drop also drops a directory the cards should write into

**Location:** `internal/planparser/targetdirs.go:101-114`

**Issue:** `removedFrom` marks every directory holding a removed ref of the cards, and the drop at line 114 applies to every `CardTargetDirs` entry in such a directory, whatever group put it there.
A card with a Delete of `internal/x/old.go` and a Create of `internal/x/new.go` whose writer deleted the old file and never wrote the new one leaves `internal/x` absent; before the diff the Create's entry reached `go test` and failed, and now it drops and the gate passes.
The same holds in a batch gate when card 1 removes a package and card 2 should re-create it.
`_lym/landing/summary.md:12-13` claims a package a card should create but did not still reaches `go test`, which this case contradicts.
Webster's batch done-checks catch a Create target or Rename pair that is not done (`internal/websterengine/recordbatch.go:94`), which is why this is MEDIUM rather than BLOCKING; the card gate itself still loses the failure it gave before.

### [LOW] An emptied directory that stays on disk still reaches go test

**Location:** `internal/planparser/targetdirs.go:114`, `internal/planparser/targetdirs.go:164-168`

**Issue:** The drop keys on `isDir`, so a package whose Go files the cards all removed while a `testdata/` folder or non-Go file keeps the directory still reaches `go test`, which fails with no Go files: the task's failure in another shape.
`isDir` also reads a permission error or a file at the path as gone.
`holdsGoFile`, already in the file, answers the question the drop asks.

## Rejected

- code-correctness F3 (`isDir` swallows stat errors other than not-exist): folded into F2, whose fix removes `isDir`; the same error-as-false reading `holdsGoFile` already applies elsewhere in `CardPackages` is the package's existing convention.
- Handler check on focus 1: `removedRefs` returns exactly `CardCovers` (Delete refs and Rename old sides) plus Move refs, matching the doc comment; a Rename old side reaches the drop only when another target names its directory, since `CardTargetDirs` emits the New side alone. No defect.
- Handler check on focus 4: both new rows test what their names say; the first fails at the base, where the Move entry counted as a written Go target. A missing Rename or nested-module row is no finding under the rubric's test-economy rule.
- Handler check on focus 5 and 6: the doc sentences agree with the code, no other doc or stencil states the `--card` drop rules, and `gatecli.cardPackages` is the only builder of a card's gate package list; no scope gap or excess.
