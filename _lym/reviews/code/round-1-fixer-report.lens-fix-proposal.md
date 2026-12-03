```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal, the added `- Bound:` line in `pattern/PATTERN-file-length.md`.

**LOW: the added line is longer than the line limit and does not break at its semicolon.**
- Changed text: `- Bound: the guard cannot tell a new ratchet entry from one listed when the cap came in, so a new file past the cap with its own entry passes; review holds the list closed.`
- Evidence: the text after the `- ` marker is about 165 characters. The prose skill's line-break rule caps a line at 119 and says to split at a semicolon where the clause after it has its own subject and verb. "review holds the list closed" is such a clause. The rule exempts only tables, blockquotes and headings, and a list item is not exempt.
- Case: edit one clause of this line later and the whole 165-character line shows as changed in the diff. The reviewer's proposed text was copied as written, so the proposal is what is wrong.
- Fix: continue the item on a second line indented two spaces, breaking after `passes;`. The first line then reads `- Bound: ... with its own entry passes;` and the second reads `  review holds the list closed.`

The content holds up:
- The claim matches the review's own reading of `fileLengthFailures`, which checks each file against whatever entry the map holds.
- Nothing else in the file contradicts it. The Rule's "No file joins the list" is now bounded by the new line.
- "review" names no tooling, so the repository's tooling-names rule is not broken.
- The two `- Bound:` lines sit together without conflict.

Throwaway repositories created: none.

Tool calls made: none. My context already held the changed file, the review and the rubric.
