```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what it forces outside the touched lines and whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. New guard `cmd/lym/filelength_test.go` (`fileLengthCap`, `fileLengthRoots`, `fileLengthRatchet`, `fileLengthMinFiles`, `lineCount`, `fileLengthFailures`, two tests).
   - **Symbols:** `lineCount` and `fileLength*` have no other declaration or caller in package `cmd/lym`. No clash. Covered.
   - **`scankit.Walk` and `scankit.RequireFloor`:** both are called as their contracts state (`scankit.go:140-151`, `284-290`). The default `Prod` filter drops `_test.go`, and `skipDir` drops `testdata` and the records dirs. A filesystem walk of `internal/` and `cmd/` finds 2258 production files, the same as `git ls-files`, and there are no untracked or ignored `.go` files. The floor of 1000 sits under that. Covered.
   - **Guard markers:** `//lym:guard` and `//lym:only parent-align finalize` match the rule in `pattern/PATTERN-test-speed.md:162-172` and the sibling guards (`baretemp_test.go:109-110`, `tierpurity_test.go:88-89` and others). There is no `//lym:watch`, which is correct for a guard over all of `internal/` and `cmd/` (`PATTERN-test-speed.md:216`). The `tiergate.Require(t, 0)` tier is right for an offline scan. Covered.
   - **Registries of guard tests:** no doc, yaml or Go registry lists guard test names or counts. A search for sibling guard names turned up only their own files and research notes. Nothing to update.
   - **`PATTERN-test-only-code`:** the helpers live in a `_test.go` file. Covered.
2. `PATTERN.md` index line under `## Code`.
   - **Format:** `internal/pattern/doc.go:45-48` defines the entry shape and `check.go:42` the `(test)` marker. The line has the backticked name, `When: rule.`, `(test)` and the background link. Its format and length are the mechanical `TestOverview_RealFilePassesCheck` and headroom checks' to judge, not this lens's. Covered.
   - **Consumers:** `internal/pattern`'s `Directive` injects the whole overview. No per-entry or per-section role map needs a new row (`pattern.go:80-96`). Covered.
3. New `pattern/PATTERN-file-length.md`.
   - **Matches the guard:** the cap, the scope (`internal/` and `cmd/`, no `_test.go`, no `testdata`), the tightening ratchet (shrink means lower the entry, at or under the cap means leave the list, a gone file means leave the list), the run at landing and the guard's path all agree with the test code.
   - **Matches the format of neighbouring files:** title, intro, `## Rule`, `## Enforcement` and a `Bound:` line, like `PATTERN-tolerant-records.md`.
   - **Other docs:** no other rule document restates a file-length rule. `docs/overview.md` cites PATTERN files only where they bear on its own topics and needs no new link. Covered.

**Rubric items in this lens**
- **Commit messages and departures:** the range is 840ea8a05 and 03c67d8b7. Neither carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no departure, no loosened check, no bug-fix answer key.
- **Declared PATTERN changes landed:** the directive declares none, so this raises nothing.
- **Stencil wording:** the diff changes no stencil, so this does not apply.
- **The repository's own rules:** besides the guard markers checked above, the cap, the roots and the floor are each one named constant, as `PATTERN-code-conventions` asks.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. Grepped for other docs and code that cite PATTERN entries, and read `internal/pattern/headroom.go`, to check whether any index or lint must change with a new entry. The manifest held no search for indexes outside `PATTERN.md`.
2. Grepped for docs indexing guard test files and for an existing file-length rule, to find documents that might restate the rule. The manifest covered only `pattern/`.
3. Grepped `internal/pattern/pattern.go` and `docs/overview.md`, to check for a section-to-role map or an overview list a new entry must join. The manifest named only the `internal/pattern` format.
4. Grepped for guard test names in yaml, Go and md, to check for a registry of landing guards. The manifest held only the marker sites.
