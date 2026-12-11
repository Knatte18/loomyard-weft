```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each reviewer proposal the fixer carried out (fix-proposal lens).

**LOW: F3 makes a markdown bullet on the next line read as a card range**

Changed text: `mentionedCardSpans` in `internal/planparser/cardorder.go`, which now matches `cardMentionRe` over the whole Intent instead of one line at a time.

The F3 proposal relies on `cardMentionRe`'s `\s*` and `\s+` matching a newline. That also lets a range dash or comma at the start of the next line join the reference.

Concrete case: card 6's Intent is `Builds on card 2\n- 4 new rows cover the edge.`
- `\s*[–—-]\s*\d+` matches across the newline into `- 4`, so the reference reads as the range 2–4.
- `UndeclaredDependencies` then reports cards 3 and 4 as well as card 2, and the plan gate raises blocking `dependency-undeclared` findings for cards the Intent never names.
- Before the change, the per-line scan read `card 2` alone, and `- 4 new rows` holds no `card` word.

`contracts/stencils/loom/loom-block-plan-cards.md:16` makes `**Intent:**` multi-line prose, and lines 56 and 66 ask an Intent to list files and tests, so a list line under a `card N` line is a shape plan writers produce. The same applies to a comma separator, as in `card 2,\n3 tests`.

Evidence: `cardMentionRe` at `internal/planparser/renumber.go:636`, `` `\b[Cc]ards?\s+\d+(?:(?:\s*,\s*(?:and\s+)?|\s+and\s+|\s*[–—-]\s*)\d+)*` ``.

A sound change keeps the wrap for `and` and a comma-then-`and` but stops a dash or a bare comma from crossing a newline. For example, the range and comma separators could use `[ \t]*` around the separator instead of `\s*`. A `TestUndeclaredDependencies` row with Intent `Builds on card 2\n- 3 rows.` wanting `[]int{2}` would pin it.

**No findings on F1, F2, F4 or F5:**
- **F1 and F5:** `loom-final-summary-spec.md` makes a record format another binary reads a one-way door. Dispatch and resume read the new edges, so `loom` is a fair blast radius. The description validator accepted both lines.
- **F2:** `ValidateReworkPlan` and `checkPartPlan` still pass `plan.Cards`, so only the plan gate narrows. A done card is never batched again, so dropping its finding there removes no reachable ordering risk.
- **F4:** I found no case where the new sentence is false. `movedSlugs` leaves the dropped card out of the moves, so its entry stays as written and `checkAfterEntries` reports it as unknown.

Throwaway repositories created: none.

Tool calls:
1. Grepped how `Intent` is parsed in `planparser` and searched the plan files for its shape, to see whether an Intent can span lines and hold list lines. My context held no parser code for that field.
2. Grepped the Intent guidance in `loom-block-plan-cards.md` and searched plan history for list lines that start with a digit, to see whether plan writers put lists in an Intent. My context held neither.
