```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not**

1. **`CardPackages` behaviour changes.** A target that is a file on disk now counts for its parent directory and names no Go source.
   - Production caller: `internal/gatecli/scope.go:934` (`cardPackages`). It passes the result through unchanged. Covered.
   - Tests: `internal/planparser/cardpackages_test.go`. The diff adds a row and fixtures. Covered. Whether that row exercises enough is the correctness lens's question.
   - Docs: `internal/gatecli/doc.go:226-229` describes `--card` as "takes the packages of the named cards" and the removed-package drop. That wording stays true under the change. Covered.
   - Repository docs and specs: no doc, stencil or spec describes `CardPackages` or how it picks packages. `docs/` holds only research data files that mention "extensionless". Nothing to update.
   - `PATTERN-sole-parsers` (ref shapes, `pattern/PATTERN-sole-parsers.md:74-86`): the new check asks the disk whether a mapped directory is a file. It adds no `refKind` and no `plan:` op, and makes no shape classification. Not violated.
   - `PATTERN-leaf-packages`: `planparser` is not a listed leaf with a no-I/O rule, and `CardPackages` already read the disk through `holdsGoFile`. Not violated.
   - The `targetdirs.go` file header ("maps a card's refs, read-only, …") stays true. Covered.
2. **New unexported helper `isFile`** (`targetdirs.go:196-200`).
   - It is called once, at `targetdirs.go:123`.
   - The named return values `isFile` in `RefScope` (`targetdirs.go:237`) and `comparedScope` (`targetdirs.go:305`) shadow it only inside those two functions, and neither calls the helper. No clash.
   - No other package-level `isFile` exists in `internal/planparser`. `validate.go:759` is `isFileRenamePair`, a different name.
3. **`CardPackages` doc comment line** (`targetdirs.go:96`). It matches the code at `targetdirs.go:121-125`. Covered.
4. **Unchanged mappers that share the ref spelling.** `CardTargetDirs` and `targetDir` keep their disk-free mapping, as the change description says. Their callers are `verifypackage.go:89` (`createdDirs`), `batcher/dag.go:188` (`cardFootprint`) and `batcher/estimate.go:368`. The diff changes none of their inputs or outputs, so nothing outside the touched lines goes stale. Whether the goal also covers them belongs to the scope lens.
5. **Commit messages and departures** (`git log` over the range, commit `a6c650c9`).
   - The `Root-Cause:` trailer names the defect the diff removes: the directory taken from the spelling, so an extensionless file read as a directory and, as a self glyph, as a Go package. That is the defect, not a symptom.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed: the diff removes or widens no assertion.
6. **Declared PATTERN changes:** the directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing to land.

**Findings:** none.

**Tool calls**
1. A grep of docs, `PATTERN.md`, `pattern/` and stencils for `CardPackages` or "extensionless", plus the background lines on planparser and the `isFile` name clash. The manifest held no doc search or pattern background.
2. A grep of gatecli help text and the `_bolt` specs and stencils for wording on how a card's packages are chosen. Not in the manifest.
3. `internal/gatecli/doc.go:205-245`, the `--card` scope doc that call 2 found. Not in the manifest.
4. `pattern/PATTERN-sole-parsers.md:72-95`, the ref-shape rule, to check the new disk check against it. Not in the manifest.

I created no throwaway repositories.
