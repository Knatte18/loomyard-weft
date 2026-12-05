```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced everything the diff's changes reach outside the lines it touches.

**Per change, the set found, covered or not**

1. **`entryCell` becomes a `boardView` method that shows the park.** All five callers are in `internal/boardengine/render.go`: the wait table, the Running table, the Done table, and both forms of the note table. Each now calls `b.entryCell`, and no other package calls it (grep). Covered.

2. **`projectFacts` now names the park.** It has two callers, `projectSectionContent` and `fileHeader`, so both the README section and the project's own board file get the park. Covered. `docs/reference/claude-accounts.md:307` describes the facts line only for the account, so the change leaves it true.

3. **New `parkText` and `parkedLabel`.** `parkText` is used only in `render.go`, and `parkedLabel` is a named constant as `PATTERN-code-conventions` asks. Covered.

4. **The package doc in `internal/boardengine/doc.go` describes the render behaviour.**
   - The new paragraph at `doc.go:179-180` documents only this package, as `PATTERN-code-conventions` requires.
   - It agrees with `doc.go:290`, which says `Parks` resolves an entry's own park, else its nearest parked project's.
   - It says "An open entry", which matches how `parkText` treats done entries.
   - Covered.

5. **Heading helpers move to `renderbody.go`.**
   - `projectBodyLines`, `forEachBodyHeading`, `codeFence`, `atxHeading`, `bodyTopHeadingLevel` and `markdownMaxIndent` have no callers outside `render.go` and `renderbody.go` (grep).
   - The removed and added bodies are byte-identical in the diff.
   - The new file opens with a file-level comment and a blank line before `package`.
   - Covered.

6. **Ratchet entry for `render.go`.** `cmd/lym/filelength_test.go` now lists 1110, and `wc -l` gives 1110. `renderbody.go` has 87 lines, under the cap, so it needs no entry. Covered, as `PATTERN-file-length` asks.

7. **Rendered README output: tests, fixtures and docs that read the entry cell or facts line.**
   - No golden or fixture under `internal` or `cmd` holds a `"parked"` key, so none asserts README output with a park.
   - Several test files contain `Parked:`. They are outside boardengine, which is the README's only renderer, so none of them reads the README. I did not open them.
   - In `plugins/ly/skills/board/SKILL.md`, line 180 describes the `list --text` park column and line 279 the README's After column. Neither describes the entry cell or facts line, so neither goes stale.
   - `docs/overview.md` says nothing about the README's cells.
   - Covered.

8. **Rubric checks.**
   - Commit message: it has no `Pattern-Departure:` trailer. Its `Root-Cause:` names the renderer never reading the park, which is the defect the diff removes.
   - Declared PATTERN changes: none are declared.
   - Stencil wording: no stencil changes.
   - Covered.

**Findings**

None. Every member of the affected set is either left true or updated in the diff.

**Tool calls**

1. Grepped `--include=*.go` across the repository for the moved and changed symbols, and grepped `.md` files for facts-line and park wording, to find callers and docs outside my context.
2. Grepped `plugins/ly/skills/board/SKILL.md` for park and README wording, `docs/overview.md` for board-README lines, and `pattern/PATTERN-code-conventions.md` for its `doc.go` rule. The first grep had named the skill file, and the other two were not in my context.
3. Read lines 270-300 of `SKILL.md` to see whether its README description covers entry cells or the facts line.
4. Searched for fixtures and tests with parked entries that could assert README output.

I created no throwaway repositories.
