---
verdict: APPROVED
findings:
  - id: F2
    carries: F2
    severity: LOW
    class: decision
    location: internal/planparser/targetdirs.go#CardPackages
    summary: An extensionless file that an earlier card in the gated set writes as a self glyph and a later card deletes or renames away is gone at gate time, so the disk check in CardTargetDirs cannot see it and ./<file> still reaches go test; the behaviour predates the diff.
    fix: "Choose one. (a) Accept the gap, as both rulings on F2 in the decision record do (parent: \"Accept the gap (a): a file an earlier card writes and a later card removes is a rare multi-card --card case, the behaviour predates this diff, and building (b) widens the task's scope past the extensionless-target count it fixes.\"; arbiter: follow-up filed as the board note planparser-exten-followup-8869ec). The code bears the premise out: CardPackages keys writtenTo and removedFrom by targetDir's spelling-only directory, and CardTargetDirs remaps only a path worktreeFile finds on disk. (b) Build it: in CardPackages, also drop an entry whose td.Dir is missing from disk and is named by a cover or Move source of a card in the set, regardless of writtenTo, with a TestCardPackages row whose cards are [edit(\"internal/gone/record#\"), deleted(\"internal/gone/record#\")] and want nil. The finding is held by the parent and no Added after Discussion entry settles it, so it stays open for the parent."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
---

### [LOW] A file written then removed within one gated card set still reaches go test

**Location:** `internal/planparser/targetdirs.go#CardPackages`

**Issue:** Carried from round 1.
The parent and the arbiter both ruled to accept the gap, and the code bears out the rulings' premise.
The finding is held by the parent, and no `Added after Discussion` entry settles it, so the carry rules keep it open as a `decision`.
At LOW it does not block.

## Prior findings

- F1 is resolved.
  `CardTargetDirs` now takes an `isFile` check and maps a non-member target that is a file to `path.Dir`, with `namesGo` false (`internal/planparser/targetdirs.go:52-54`).
  Every consumer passes a check:
  `CardPackages` and `createdDirs` pass `worktreeFile(root)`,
  while `cardFootprint` and `loadCard` pass `sizes.IsFile`, which `diskSizes` answers from its root and `treeSizes` from the commit's tree.
  `loadCard` therefore hands `TestFiles`, and so `os.ReadDir`, the parent directory, never the file.
  For an Edit group the remap runs too, since every non-Rename group's refs go through the same `add` closure.
  The fixer used a function where the finding asked for a worktree string.
  The reason holds: `cardFootprint` and `loadCard` reach the disk only through `SizeSource`, which holds no exposed root.

## Focus

- Focus 1: every consumer counts an existing extensionless file for its parent directory, as F1 above sets out.
  With an empty root, `worktreeFile("")` stats relative to the process directory.
  That matches how `holdsGoFile` and `missingPackageArgs` already join the same root, so the diff adds no new kind of root handling.
  `treeSizes.IsFile` relies on go-git's `tree.File`, which returns `ErrFileNotFound` for a directory, so a directory reads as no file there.
- Focus 2: yes, `CardPackages` still lists `./<file>` in that state.
  Both rulings settle it as an accepted gap, and the change description makes no claim about it.
  It stays carried as F2.

## Rejected

- In `CardPackages`, `removedFrom` and `writtenTo` are still keyed by spelling-only directories, so an extensionless file target is keyed by its own path rather than its parent.
  This changes no result: such a target never names Go,
  so its parent drops out through `!(td.NamesGo || holdsGo)` when it holds no `.go` file, and `removedPackage` needs `!holdsGo` anyway.
- `treeSizes.IsFile` reads a whole blob to test whether it exists.
  This is calibration tooling outside the gated hot path, and no BLOCKING finding arises from it.
