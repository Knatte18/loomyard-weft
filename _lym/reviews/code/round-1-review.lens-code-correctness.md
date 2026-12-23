```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `7a855cdab..HEAD`. I traced each case by hand and ran nothing.

**Functions and branches, with the case run**

`internal/planparser/renumber.go`
- `numberListPattern` / `cardMentionRe`
  - `cards 1, 4 to 9, 12 and 26`, `cards 21 through 23` and `card 5 or 6` are matched whole. Correct.
  - `cards 15/16`, `cards 4, & 9`, `cards 4..8` and `cards 4 and/or 5` stop at the first number. Incorrect (F1).
  - `card 5 to 3 files` takes the count in as a card number. Incorrect (F2).
- `mentionNumberRe`: `4 to 8` gives 4, `to`, 8, and the word marks a range. Correct.
- `mapsFaithfully`
  - `2 to 5`, remove 3: kept. Correct.
  - `2 to 5`, insert 2: becomes 3 to 6. Correct.
  - `2 to 5`, insert 6: unchanged. Correct.
  - `1, 4 to 9`, remove 3: the range state resets per number. Correct.
- `renumberReferences`
  - Empty text gives one skipped line and no output. Correct.
  - A skipped line masked as `.` lets no reference wrap into or out of it. Correct.
  - Line count and byte offsets stay aligned after masking. Correct.
- `blankWrappedMentions`
  - `cards 4 to\n8`: both lines reported, neither rewritten. Correct.
  - `cards 1 and\n2`, remove 3: no changed number, so left silent. Correct.
  - `card 5,\n\n6 x`: reported across the blank line. Conservative, acceptable.
  - `> cards 4 and\n> 5`: the wrap is not seen. Incorrect (F4).
- `changesNumberIn`
  - No numbers gives false, and the removed number gives true. Correct.
  - Digits next to `_` are missed. Incorrect (F5).
- `cardMentionSpans`: `insert-card 3` is dropped, and an empty string gives none. Correct.
- `rewriteCardMentions`
  - Nil cells behave as before. Correct.
  - Cell spans and `card N` spans in one row are sorted and cannot overlap, since a pure list cell holds no `card` word. Correct.
- `keepFrozenLines` with the new mentions: a line with both a rewrite and a mention is held once and restored, and a wrapped pair is held as two lines. Correct.
- Failure paths: the new code calls nothing that can fail except `Atoi`, whose overflow behaviour the diff does not change. All of it runs before the journal is written, so no partial state results.

`internal/planparser/tablecells.go`
- `tableCells`
  - One line, or no delimiter row: none. Correct.
  - A row with more cells than headers: the extra cells are ignored. Correct.
  - The table ends at a line without a pipe. Correct.
  - A table opening on a list-marker line: columns shift. Incorrect (F3).
  - A blockquoted table is not seen. Incorrect (F4).
- `cellSpans`: `a \| b`, an empty middle cell, no outer pipes, a trailing `\r` and a trailing backslash are all correct. A pipe inside inline code splits the cell, as GFM does. Correct.
- `cellReferences`
  - Under `Cards`: `4`, `**1, 4 to 6**`, `3` (removed), `5 (tests)`, `4/5`, `#5`, `4-beta, 5` and `card 5` are each rewritten or reported. Correct.
  - Under `Tests`: `5` is silent, as documented.
  - Under another header, `5,120` or `2026-12-23` reads as a card list. Incorrect (F6).

`internal/planparser/cardorder.go`
- `mentionedCardSpans`: `cards 1 to 3` names 1, 2 and 3. Correct. `card 1 to 3 more packages` names 2 and 3 as well. Incorrect (F2).

**Findings**

**F1. MEDIUM, design, `internal/planparser/renumber.go:704`.**
A list or range joined by a separator the pattern lacks is still half rewritten, with nothing in `prose_mentions`.
- Removing card 3 turns `Cards 15/16` into `Cards 14/16`. `cards 4, & 9` becomes `cards 3, & 9`, because `&` is accepted only without a comma. `cards 4..8` and `cards 4 and/or 5` fail the same way.
- This is the defect the board entry describes, moved to other separators. The entry asks that a reference be rewritten or reported.
- The slash form is in real use: the handler's search of the repository's docs shows "Cards 15/16, 19/21 and 22/23 are in order".
- Fix: add `/` and `, &`, and report a line where a matched reference is directly followed by an unrecognised joiner and a number.
- Evidence: `renumber.go:704`, `:707`, `:835-863`.

**F2. MEDIUM, design, `internal/planparser/renumber.go:704`.**
`to`, `through` and `or` after a singular `card N` take in a following count.
- Removing card 2 turns `Split card 5 to 3 files` into `Split card 4 to 2 files`. The count is corrupted and listed as a good rewrite. Before the diff only the 5 changed.
- Through `mentionedCardSpans`, `Extends card 1 to 3 more packages` in card 4's Intent now names cards 2 and 3, which raises a false BLOCKING `dependency-undeclared` for each.
- `and` and the comma already had this weakness; the diff widens it to `to`, the likeliest word before a count.
- Fix: let the range words extend only a plural `cards`, and report the singular form when its second number would change.
- Evidence: `renumber.go:704`, `:850-854`; `cardorder.go:135-149`; `internal/loomshed/plancontext.go`, `undeclaredDependencyFindings` (`SeverityBlocking`).

**F3. LOW, design, `internal/planparser/tablecells.go:52-56`.**
A table whose header row opens on a list-marker line has its columns shifted by one, so a count is rewritten as a card.
- For `- | Card | Tests |`, `cellSpans` returns the headers `- `, `Card`, `Tests`. The body row `  | 5 | 9 |` returns `5`, `9`.
- The 9 then sits under `Card` and becomes 8, while the real card number 5 is left silent.
- Fix: strip a leading list marker before splitting the header row.
- Evidence: `tablecells.go:37-44`, `:52-56`.

**F4. LOW, design, `internal/planparser/tablecells.go:12` and `internal/planparser/renumber.go:778`.**
Blockquoted text escapes both new readers without a report.
- `> | --- |` does not match `tableDelimiterRe`, so a quoted card column is left stale.
- `> cards 4 and` followed by `> 5` has its 4 rewritten and its 5 left, because `\s+` does not cross the `> ` marker.
- Evidence: `tablecells.go:12`; `renumber.go:704`, `:782`.

**F5. LOW, design, `internal/planparser/tablecells.go:20`.**
`bareNumberRe` uses `\b`, and `_` is a word character, so underscore emphasis hides a number from the report.
- `_5_ (tests)` under `Cards`, and `_5, 6_` under `Notes`, are neither rewritten nor reported.
- `cellNumberListRe` does allow `_` emphasis, so the two patterns disagree.
- Evidence: `tablecells.go:18`, `:20`, `:81-88`.

**F6. LOW, design, `internal/planparser/tablecells.go:86`.**
A thousands separator or an ISO date in any column counts as a list of card numbers.
- `5,120` under `Tests` or `2026-12-23` under `Date` puts the row in `prose_mentions` when 5, 12 or 23 is a changed card.
- This only over-reports; nothing is rewritten wrongly.
- Evidence: `tablecells.go:18`, `:86-88`; `renumber.go:704`.

**Tool calls:** none. No throwaway repository was created.
