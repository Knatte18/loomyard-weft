```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (F2 and F3), its callers, and whether its new tests fail when the fix is undone.

**LOW, a new false positive in `mentionedCardSpans` (F3).** The changed text is the whole-text matching of `cardMentionRe` in `internal/planparser/cardorder.go#mentionedCardSpans`. Now that a reference can run past the end of a line, the range branch `\s*[–—-]\s*` also matches a newline followed by a list bullet. Take an Intent whose line ends in `card 3` and whose next line is the bullet `- 5 files change`. The text reads as `cards 3–5`, so a card numbered 4 below the checked card draws a `dependency-undeclared` finding it did not draw before. The list joiner `\s*,\s*` also reaches the next line when a line ends in `card 1,` and the next opens with a number. The same matches already happened within one line, so the effect is narrow. Evidence: `renumber.go:636` gives `cardMentionRe` as `` `\b[Cc]ards?\s+\d+(?:(?:\s*,\s*(?:and\s+)?|\s+and\s+|\s*[–—-]\s*)\d+)*` ``, and in RE2 `\s` matches `\n`.

The rest of the change checks out:
- **F2, a step-by-step run:** with card 1 done, `cards` holds only card 2. The set of checked card numbers is {2}. `UndeclaredDependencies` returns card 1, which is skipped because 1 is not in the set, so there is no finding.
- **F2, callers:** `ValidateReworkPlan` and `checkPartPlan` pass `plan.Cards`, so every earlier card is in the set and their behaviour is unchanged. `planContextFindings` is the only caller of `undeclaredDependencyFindings`.
- **F3, callers:** `mentionedCardSpans` has only one caller, `UndeclaredDependencies`. `cardIDTokens` and `maskCardIDs` work on the whole text as they did on one line, because a newline is not an id byte and masking keeps every byte offset in place.
- **New tests:** the gate showed both new rows failing with the fix undone, `DependencyOnDoneCardPasses` and `a list wrapped across lines names each card in it`.

I created no throwaway repository.

Tool calls:
- One grep for the callers of `mentionedCardSpans`, `undeclaredDependencyFindings` and `UndeclaredDependencies`, because my context did not list every caller of the changed functions.
