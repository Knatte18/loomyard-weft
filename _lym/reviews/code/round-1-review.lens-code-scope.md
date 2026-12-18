```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record and report unrequested scope or unbuilt goal points.

**Decisions (decision record alone, `_lym/discussion/decision-record.md` `## Goal`; it has no `Added after Discussion` entries):**
- G1: one task shortens every long entry's wording and moves the detail to its background file, leaving the rules unchanged (`decision-record.md:13`).
- G2: the target is a margin under the line, such as 2 KiB (`decision-record.md:14`).
- G3: a Discussion that declares a new PATTERN entry also states which entries it shortens, when the entry would pass the line (`decision-record.md:15`).

**Changes and what they trace to:**
- C1, the rewrites of 40 entry lines in `PATTERN.md` (commit b50290cda, `001-root.diff:9-127`), traces to G1 and G2.
  - The ID, `(test)` marker and background link of every entry are unchanged.
  - No background file is edited, because the commit claims every dropped clause is already in the background.
  - Whether each dropped clause keeps its strength belongs to the other lenses and the handler, not to scope.
- C2, the new sentence in `contracts/specs/loom-discussion-spec.md` (`002-contracts-specs.diff:9-10`), traces to G3.
- C3, the new bullet in `contracts/stencils/pattern/pattern-directive-designer.md` (`003-contracts-stencils-pattern.diff:9`), traces to G3.
  - Its clause "moving their detail to the background files" follows G1's method.

**Decisions and the changes that build them:**
- G1 is built by C1.
  - The entries left untouched are all short: of the entries ranked by rule-text length, the longest untouched ones are `PATTERN-owner-machine` at 184 characters and `PATTERN-shuttle-provider-seam` at 178.
  - The rewritten entries go up to 217 characters, so no long entry was left out.
- G2 is built by C1.
  - The file measured 13,334 bytes against the 15,564-byte line (`internal/pattern/check.go:19`, 16384 × 95 / 100), a margin of 2,230 bytes, which is at least 2 KiB (2,048).
- G3 is built by C2 and C3.

No `Pattern-Departure:` trailers appear in the range (`git log` above), and none are needed.

**Findings:** none. Every change traces to a goal point, and every goal point has a change that builds it.

Tool calls: none. The diff pieces, the decision record, `git log`, the byte measurements and the rule-text lengths were already in my context.
