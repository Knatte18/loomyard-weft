---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/planparser/targetdirs.go#CardTargetDirs
    summary: The goal asks internal/planparser to count an extensionless file target for its parent directory, but only CardPackages does; CardTargetDirs still returns the file as a Dir, so batcher's estimate hands a file to os.ReadDir and fails with a not-a-directory error for a card that edits an existing extensionless file.
    fix: "In internal/planparser/targetdirs.go, give CardTargetDirs a worktree string parameter and apply the remap inside its add closure: when filepath.Join(worktree, filepath.FromSlash(dir)) is a file (isFile), use path.Dir(dir) as the key and treat that target's namesGo as false. Then drop the remap from CardPackages and pass worktree to CardTargetDirs there. Update the other callers to pass their worktree root: internal/planparser/verifypackage.go createdDirs, internal/batcher/dag.go cardFootprint and internal/batcher/estimate.go (diskSizes holds root at estimate.go:33). Add a row to the CardTargetDirs table test in internal/planparser/targetdirs_test.go with an extensionless file on disk that maps to its parent. Unverified: whether createdDirs and cardFootprint have a worktree root in reach from their callers. I did not read those call chains. If one has no root, it passes an empty string, which leaves the old spelling-only mapping for that caller."
  - id: F2
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/planparser/targetdirs.go#CardPackages
    summary: An extensionless file that an earlier card in the gated set writes as a glyph and a later card deletes or renames away is gone at gate time, so the disk check cannot see it and ./<file> still reaches go test; the behaviour predates the diff.
    fix: "Choose one. (a) Accept the gap: it needs a multi-card --card gate where a later card removes a file an earlier card wrote as a self glyph. (b) Build it: in CardPackages, also drop an entry whose td.Dir is missing from disk and is named by a cover or Move source of a card in the set, regardless of writtenTo. Add a row to TestCardPackages with cards [edit(\"internal/gone/record#\"), deleted(\"internal/gone/record#\")] and want nil. Unverified: whether a --card gate ever runs before every named card has run. The rule in (b) assumes it does not."
---

### [MEDIUM] Extensionless file targets are remapped only in CardPackages, not in CardTargetDirs

**Location:** `internal/planparser/targetdirs.go#CardTargetDirs`

**Issue:** The amended entry's Idea is that `internal/planparser` counts a card target that is an extensionless file for its parent directory, as it does for a file with an extension.
The diff makes that remap only inside `CardPackages` (`targetdirs.go:121-125`).
`CardTargetDirs` and `targetDir` still read the spelling alone (`targetdirs.go:42-56`, `:404-419`).
The change description (`_lym/landing/summary.md:14-15`) states this narrowing as a design decision, and no ruling or added entry backs it.
Its callers still see the file as a directory:

- `internal/batcher/estimate.go:368-370` passes `targetDir.Dir` to `diskSizes.TestFiles`, which calls `os.ReadDir` (`estimate.go:56-62`).
  On a regular file that returns a not-a-directory error, which is not `fs.ErrNotExist`, so the estimate fails.
  This happens for any card that edits an extensionless file already on disk.
- `internal/batcher/dag.go:188` keys the footprint as `dir:<file>`, not as the parent.
- `internal/planparser/verifypackage.go:89` admits the file path as a created directory.

The verify-gate failure the entry reports is fixed.
The root cause the `Root-Cause:` trailer names, a directory taken from the spelling alone, remains in the shared mapper.

### [LOW] A file removed later in the gated set still reaches go test

**Location:** `internal/planparser/targetdirs.go#CardPackages`

**Issue:** Take cards `[edit("x/record#"), deleted("x/record#")]` gated together.
`targetDir` gives `x/record` with namesGo true.
`isFile` is false because the file is gone.
`removedFrom["x/record"]` and `writtenTo["x/record"]` are both true, so `removedPackage` is false and `./x/record` is listed (`targetdirs.go:105-128`).
The pre-change code behaves the same.
The disk check cannot reach this case, which focus entry 1 names.

## Rejected

- The removedFrom/writtenTo lookups use the remapped dir while the maps are filled with the spelled dir (focus entry 2). Not a defect: a remapped entry has namesGo false, so it is kept only when holdsGo is true, and holdsGo true makes removedPackage false whatever the maps hold. A Move source or Rename old side is gone at gate time, is not remapped, and still matches its own key (lens:code-correctness cases 4 and 6).
- The `isFile` named results in `RefScope` and `comparedScope` shadow the new helper. Neither function calls the helper, and the build compiles (lens:code-affected-set).

Ground truths I judged against:

- Rename (the card-16 shape the entry reports): only the New side enters `CardTargetDirs` (`targetdirs.go:61-65`). It is on disk at gate time, so it remaps to its directory, which drops out when it holds no `.go` file. The reported failure is fixed.
- Move source and Delete: the Move source is gone at gate time and drops out through removedPackage; a Delete is DeleteOnly.
- The new test row (`cardpackages_test.go:94-98`) covers the parent kept for its `.go` file and the not-named-Go rule through the dropped `testdata` directory.
  It fails without the change.
  The nested-module path takes the remapped dir through the same `ModuleOf` call as any other entry and needs no row of its own under the test-economy rule.
- The commit's `Root-Cause:` trailer names the defect, not a symptom.
  The `two-way` door and the `planparser` blast radius match a change that touches no record format, config or data.
