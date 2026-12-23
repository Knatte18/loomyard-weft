---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planparser/renumber.go:704
    summary: "A reference joined by a separator numberListPattern lacks (`cards 15/16`, `cards 4, 5, & 6`, `cards 4 and/or 5`, `cards 4..8`, `cards 4 thru 8`, `cards 4 up to 8`) has its head rewritten and its tail left stale, with nothing in prose_mentions"
    fix: "In internal/planparser/renumber.go, extend numberListPattern so a comma may be followed by `&` as well as `and` or `or`, and so `/`, `and/or` and `thru` join numbers; add `thru` to the range words of mentionNumberRe. For joiners left out, add one regexp matched against the masked text directly after a reference's span in rewriteCardMentions: a joiner such as `..`, `+`, `until`, `till`, `up to`, `then` or `plus`, with an optional comma before it, followed by a number. When it matches and edit.changesNumberIn holds for the reference with that tail, keep the reference whole and set kept, so the line is reported. Extend listedRow in internal/planparser/renumber_test.go with a line holding `cards 15/16`, one holding `cards 4, 5, & 6` and one holding `cards 4..8`; add no new test function."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/planparser/renumber.go:704
    summary: "`to` and `through` after a singular `card N` swallow a following count: removing card 2 turns `Split card 5 to 3 files` into `Split card 4 to 2 files`, and `Extends card 1 to 3 more packages` in an Intent raises false BLOCKING dependency-undeclared findings for cards 2 and 3"
    fix: "Read `to` and `through` as range words only after the plural `cards`. In rewriteCardMentions (internal/planparser/renumber.go), when a reference opens with the singular `card` or `Card`, holds a word range mark and edit.changesNumberIn holds for it, leave it whole and set kept, so its line is reported. In mentionedCardSpans (internal/planparser/cardorder.go), for such a singular reference count only the numbers before the first word range mark. Keep `card 5 or 6` as it is, since listedRow pins it. Add a line `Split card 5 to 4 files.` to listedRow, expected unchanged and reported, and a row to TestUndeclaredDependencies whose Intent is `Extends card 1 to 3 more packages.` and whose want is card 1 alone. If F1 adds `thru`, treat it the same way."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/planparser/tablecells.go:85
    summary: "A lone changed number under a header that does not say card, such as `5` under `Depends on`, `After` or `#`, is neither rewritten nor reported, while the board entry asks that card numbers in table cells be rewritten or reported"
    fix: "In cellReferences (internal/planparser/tablecells.go), report a cell that holds only a number list under any header, a lone number included: replace the isLongList condition with `list != nil`, keeping the cardWordRe alternative. Update the doc comment of cellReferences. Change the matching sentences in contracts/specs/loom-plan-spec.md (drop the sentence that a lone number is neither rewritten nor reported, and turn `a list of numbers under any other header` into one or more numbers), in both help texts of internal/loomcli/renumber.go, and in _lym/landing/summary.md, including its design decision on lone numbers. In listedRow the `Tests` counts 4 and 9 are moved card numbers, so set them to 1 or 2 where a row is meant to stay unreported, and give one row a lone moved number under that header that is expected in the report."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planparser/tablecells.go:29
    summary: "A table or wrapped reference behind a block marker is misread: `- | Card | Tests |` shifts the header columns by one so the Tests count is rewritten and the card number is not, a blockquoted table is not seen at all, and `> cards 4 and` over `> 5` is half rewritten with no report"
    fix: "In renumberReferences (internal/planparser/renumber.go), blank the leading blockquote markers (`>` with its spaces) of each masked line with spaces of the same length before blankWrappedMentions, so a quoted reference that wraps is seen. Pass tableCells a copy of the lines whose leading blockquote markers and list marker (`-`, `*`, `+` or digits followed by `.` or `)`) are blanked to the same length, so byte spans still fit the original lines. Do not blank list markers in the lines blankWrappedMentions reads, since a bullet on the next line must extend no reference."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planparser/tablecells.go:20
    summary: "bareNumberRe uses \\b and `_` is a word character, so a number in underscore emphasis, such as `_5_ (tests)` under Cards or `_5, 6_` under Notes, is neither rewritten nor reported, though cellNumberListRe admits `_`"
    fix: "In cellReferences (internal/planparser/tablecells.go), replace each `_` of the cell's text with a space before the text is given to bareNumberRe and to changesNumberIn. The list match and its spans keep reading the original text."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/planparser/tablecells.go:14
    summary: "cardColumnRe also takes `Card(s)`, `Card #`, `Card no.` and `Card number` as card columns and rewrites their cells, while the plan spec and both help texts say only `Card` or `Cards` is rewritten and a number under another header that says card is reported"
    fix: "Narrow cardColumnRe to `card` or `cards` with optional emphasis, dropping the `(s)` and `#`, `no.`, `number` parts, so those headers fall to cardWordRe and their rows are reported, as contracts/specs/loom-plan-spec.md and the help in internal/loomcli/renumber.go state."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/planparser/renumber.go:752
    summary: "A bare reference in a Card Index line's intent text, such as `4 — delta — runs after cards 4 to 8`, is skipped, so it goes stale without a rewrite or a prose_mentions line, though the help says references in the overview are rewritten or reported"
    fix: "In renumberReferences (internal/planparser/renumber.go), report a skipped Card Index line whose card references hold a changed number: for a skipped line, run cardMentionSpans over its masked text and set keptAt when edit.changesNumberIn holds for a span. Exclude line 0 of a card file, which is its heading, and the line insert-card has just added, whose intent the caller wrote. Leave the line's text as it is. The existing rows built on refsPlan expect delta's line `intent of delta after card 3` unreported, so add its mention to the rows that move or remove card 3, and update the skip sentences in the doc comment of renumberReferences."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/planparser/renumber.go:68
    summary: The ProseMention doc comment says the line holds a card reference the renumber did not rewrite, but the type now also carries table rows whose number may not name a card
    fix: "Reword the first line of the ProseMention doc comment in internal/planparser/renumber.go to: ProseMention is one plan line a renumber left holding a card reference, or a possible one, that it did not rewrite."
---

The diff fixes every form the board entry names: `cards N to M`, a comma list mixed with ranges, and a card column of a table.
`lym gate test ./internal/planparser` passed on this tree.
I ran the new reference pattern and the header pattern through `grep -P` for the shapes in F1, F2 and F6; the other cases are traced by reading.

### [MEDIUM] Other joiners are still half rewritten in silence

**Location:** `internal/planparser/renumber.go:704`

**Issue:** The pattern stops at any joiner it does not list, and `rewriteCardMentions` then rewrites the part it matched.
`cards 15/16` matches as `cards 15`, `cards 4, 5, & 6` as `cards 4, 5`, and `cards 4..8`, `cards 4 thru 8` and `cards 4 up to 8` as `cards 4`.
This is the failure the board entry reports, with other separators, and nothing reaches `prose_mentions`.
The slash form occurs in this repository's own documents: "Cards 15/16, 19/21 and 22/23 are in order".
The code-scope lens found the same defect.

### [MEDIUM] A count after `card N to` is read as a card

**Location:** `internal/planparser/renumber.go:704`

**Issue:** `Split card 5 to 3 files` matches as `card 5 to 3`, so removing card 2 also changes the count, and the envelope lists it as a good rewrite.
Before the diff only the 5 changed.
`mentionedCardSpans` reads the same pattern, so `Extends card 1 to 3 more packages` names cards 2 and 3.
`undeclaredDependencyFindings` raises each as BLOCKING, which refuses a valid plan.
The board entry asks for `cards N to M`, in the plural.

### [MEDIUM] A lone card number under another header is silent

**Location:** `internal/planparser/tablecells.go:85`

**Issue:** `cellReferences` reports a cell under a header without the word card only when it holds two or more numbers.
A `Depends on` or `#` column with one card per row therefore goes stale with no report.
The board entry asks for card numbers in table cells to be rewritten or reported.
The exclusion is the writer's own choice, and no added entry licenses it.
Reporting counts too costs noise, but a report changes no text.

### [LOW] Tables and wraps behind a block marker are misread

**Location:** `internal/planparser/tablecells.go:29`

**Issue:** For `- | Card | Tests |` the header splits into `- `, `Card` and `Tests`, while the body row `  | 5 | 9 |` splits into `5` and `9`.
The 9 then stands under `Card` and is rewritten, and the 5 is left.
`> | --- |` does not match `tableDelimiterRe`, so a quoted table is never read.
A quoted reference that wraps is not seen as wrapped, since `\s+` does not cross the next line's `>`.

### [LOW] Underscore emphasis hides a number from the report

**Location:** `internal/planparser/tablecells.go:20`

**Issue:** `\b` does not hold between `_` and a digit, so `bareNumberRe` finds no number in `_5_ (tests)`.
`changesNumberIn` then answers false and the row is not reported.

### [LOW] The card column pattern is wider than its documentation

**Location:** `internal/planparser/tablecells.go:14`

**Issue:** The pattern matches `Card(s)`, `Card #` and `Card number`, so their cells are rewritten.
The plan spec and both help texts limit the rewrite to `Card` or `Cards` and say a number under another header that says card is reported.

### [LOW] References in Card Index intents go stale unreported

**Location:** `internal/planparser/renumber.go:752`

**Issue:** Index lines are skipped for bare references.
The skip predates the diff, but the entry asks that any reference the verb cannot rewrite be reported, and the help promises it for the overview.
The `remove in the middle` row holds the case: delta's index line still says `card 3` after gamma became card 2, and the expected report does not name it.

### [NIT] `ProseMention`'s doc comment is out of date

**Location:** `internal/planparser/renumber.go:68`

**Issue:** The comments of `RenumberResult` and `renumberEnvelope` were updated for table rows that may not name a card, and this one was not.

## Rejected

- code-correctness F6, a thousands separator or a date read as a number list: it only adds a line to check by hand, and the plan spec says a list of numbers under any other header is reported.
- code-scope finding 1, unlisted joiners: the same defect as F1, merged there.
- A `Cards` column that holds counts is rewritten: the change description states it, each change is listed under `rewritten_refs`, and the entry asks for card numbers in cells to be rewritten.
- A reference that wraps across a blank line is reported: this only adds a line to check, and nothing is rewritten.
- No test row for `insert-card` or frozen text with the new forms: both run through the same `renumberReferences` and `keepFrozenLines` code that existing rows cover, so the test-economy rule asks for no further row.
