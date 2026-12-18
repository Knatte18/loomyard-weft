```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness lens of the diff dc29f47b..HEAD.

**List: each function or branch, the case I ran, and the result**

The diff adds or changes no Go function, branch or error path. It touches only `PATTERN.md`, `contracts/specs/loom-discussion-spec.md` and `contracts/stencils/pattern/pattern-directive-designer.md`. So the only code paths this lens can run are the machine readers of those files, fed the new content:

- **`pattern.Headroom(base, head, 0)` as `patternlint.Lint` calls it**
  - Inputs: base = 15,636 bytes at dc29f47b, head = 13,334 bytes (`wc -c`). There is no parent merge, so mergedBytes is 0.
  - The limit is max(15636, 15564, 0) = 15636, and 13,334 is not above it, so there is no finding.
  - Correct. A shrinking overview passes (`internal/pattern/headroom.go:11-12`, `internal/patternlint/doc.go`).
- **`pattern.Headroom` after the change, for a later branch from this tree**
  - The limit is max(13334, 15564, 0) = 15564. That leaves 2,230 bytes of room, which matches the commit message (15564 − 13334 = 2230).
  - Correct.
- **Entry rule-text cap (`pattern.MaxEntryTextChars` = 280, `internal/pattern/check.go:25`), over every entry line at HEAD**
  - Each line has its name, ` (test)` and background link stripped. The longest rule text is 217 characters (`PATTERN-lym-files`).
  - Every entry is under the cap. Correct.
- **Entry-line shape for the parsers (`` - `ID` — text [(test)] [— [background](...)] ``)**
  - Every rewritten line keeps its ID, its `(test)` marker and its background link unchanged (diff 001, lines 9–127).
  - `PATTERN-config-key-names` keeps no background link, the same as at the base.
  - Correct.
- **The new instruction against the lint's real trigger**
  - The spec and stencil say "would take `PATTERN.md` past its headroom line".
  - The lint fails on growth above max(base, HeadroomBytes, merged).
  - For a base under the line, both trigger at the same point.
  - For a base already over the line, the lint fails any growth, which is also "past the line".
  - No case gives a wrong result. Correct.

**Findings**

None. The diff changes no executable code, and every machine-read surface it touches still parses and passes its checks with the new content.

Tool calls: none. No throwaway repositories created.
