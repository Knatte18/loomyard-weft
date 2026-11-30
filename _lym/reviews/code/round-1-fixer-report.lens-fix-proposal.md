```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I challenged the proposed F1 and F2 text that the fixer applied to `_lym/landing/summary.md`.

1. **LOW**
   - **Changed text:** `_lym/landing/summary.md:22-23` (F1): "The match is the no-gate item's opening clause … it stops before the clause that names item 1's run".
   - **Problem:** the match is not a whole clause, and what follows it is not a separate clause.
   - **Evidence:** `darn-fragment-make-change-gated.md:31` reads "3. Run no `lym gate test` yourself beyond the run item 1 names." That sentence is one imperative clause, and "beyond the run item 1 names" is a prepositional phrase inside it, holding only the small relative clause "item 1 names". The match (``3. Run no `lym gate test` yourself``) is therefore the opening *part* of the item's first clause. A reader would take "opening clause" to include the "beyond …" qualifier, which the match leaves out.
   - **Possible wording:** "The match is the opening words of the no-gate item, which only the gated fragment carries; it stops before the words that name item 1's run, so a change to them leaves the match intact."

F2: I built no breaking case.
- Decision record lines 6 and 21 call the two constants "new" in that run, deleted before the landing. That agrees with "added … and removed them … before it landed, so that commit carries neither".
- Line 24, "Nothing remains of the deleted assertions", still has its antecedent in "removed them and their assertions".

The other claims in F1 hold: the grep finds the match only in the gated fragment, and a change to the "beyond …" words leaves the match intact.

No further tool calls.
