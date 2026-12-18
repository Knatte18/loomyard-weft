---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planparser/targetdirs.go#refRemovesDir
    summary: a removed file with no extension never takes away the directory it lies in, contrary to refRemovesDir's doc, and the doc states an emptiness condition the function does not check
    fix: "In refRemovesDir (internal/planparser/targetdirs.go:247-259), replace the two return branches with `return path.Dir(scope) == dir || scope == dir || strings.HasPrefix(dir, scope+\"/\")`, so a removed ref of any shape also accounts for its parent directory. This is safe because the only caller, removedByLaterCard, first requires dir to be missing from disk. Rewrite the doc lines after the first to: `A removed file, with or without an extension, can take away the directory it lies in.` / `A removed directory or package can take away itself, every directory under it and the directory it lies in.` / `A removed member takes away code, never a directory.` Add no test row: the case is narrow and guards nothing critical, so the test-economy rule admits none."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/planparser/targetdirs.go#CardPackages
    summary: the goal asks to fix a defect, yet no commit of the range carries a Root-Cause trailer naming it
    fix: "Make the fixer's commit for this round carry the trailer `Root-Cause: CardPackages decided whether a directory leaves the package list only from writtenTo and removedFrom pooled over the whole card set, never from card order and the disk, so a path one card writes and a later card removes stayed listed after it was gone.` A new commit, never an amend."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:230
    summary: "the doc line says a later named card, but the code compares card numbers, not the order of the --card ids"
    fix: "In internal/gatecli/doc.go:230 replace the line with `// A path one named card writes and a named card numbered after it removes is left out once it is gone from disk.`"
---

The diff makes the change the goal asks for.
A target that one card writes and a higher-numbered card in the set deletes, renames away or moves away now drops out of `CardPackages` once it is missing from disk.
This covers the extensionless file of the goal's example and a removed Go directory.
The missing-on-disk condition answers the goal's question of whether a `--card` gate can run before every named card has run.
Before a later card runs, the path is still on disk and stays listed.
Once it is gone, `go test` could not run it anyway, so the drop is safe in both orders.
The rule compares `card.Number`, so the order of the `--card` ids does not change the result.
The two new test rows each fail without the part of the change they guard:
the first fails if the rule is removed, since `writtenTo` keeps both entries otherwise,
and the second fails if the disk check is removed.
`_lym/landing/summary.md` matches the diff.
Its `two-way` door holds, since the diff changes no record format, config meaning or data.
Its blast radius `gatecli` names the only caller.

### [LOW] A removed extensionless file never accounts for its parent directory

**Location:** `internal/planparser/targetdirs.go:243-259`

**Issue:** `RefScope` reports `isFile` false for a ref with no extension, such as `internal/gone/record#`.
`refRemovesDir` then takes the directory branch, which matches only the ref's own path and the paths under it, never `internal/gone`.
The doc says "A removed file takes away the directory it lies in", so a parent directory emptied only by deleting an extensionless file stays listed after it is gone.
The doc's "once that directory holds nothing else" names a condition that `refRemovesDir` never checks.
Its caller checks it, through the missing-on-disk test.

### [LOW] No Root-Cause trailer on a bug fix

**Location:** `internal/planparser/targetdirs.go:176`

**Issue:** The goal describes a defect: `go test` still received `./<path>` for a path a later card removed.
The rubric requires a commit of the range to carry a `Root-Cause:` trailer when a decision record alone asks for a bug fix, and commit 0811d65 carries none.

### [NIT] The gatecli doc says "later named" where the code means numbered after

**Location:** `internal/gatecli/doc.go:230`

**Issue:** `readCards` returns cards in the order of the ids, so "a later named card" reads as the order of the `--card` flags.
The code compares `card.Number`, and the `CardPackages` doc comment says "numbered after".

## Rejected

- Focus item 4, that the first new test row tests two cases in one `want: nil`: both cases are entries of the same rule, and either one breaking makes the result non-nil, so the row catches a break of each.
- Focus item 1, that a still-later card writing the path again is wrongly dropped: only the earlier card's entry drops, and the later card's own entry is evaluated against cards numbered after it, so it stays as before (lens:code-correctness case 8).
