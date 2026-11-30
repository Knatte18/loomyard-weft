```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the two edits to `_lym/landing/summary.md`.

**LOW**, `_lym/landing/summary.md` lines 6-8 ("Its run added the constants … and removed them … before it landed, so that commit carries neither.")
- **Finding:** the sentence misreads against the text around it. "and removed them" follows the relative clause "which pinned static prose …", so it reads as if the constants removed themselves, not "Its run". "Its run" also has no antecedent a reader of the description knows: line 4 introduces only a commit, `41c7557e0`, and no run of it. "before it landed" then has an unclear "it".
- **Evidence:** "Its run added the constants `gatedReportedFailureRun` and `gatedReportedFailureAsk`, / which pinned static prose in the gated Step 4 fragment, and removed them and their assertions before it landed,". The text is the review's proposed wording, carried over unchanged.

No other disagreement found:
- Line 24, "Nothing remains of the deleted assertions", still agrees with the new lines 6-8.
- "The commit shortened …" agrees with the `git show 41c7557e0` output.
- The new lines 22-23 agree with the stencil grep and with item 3 of the gated fragment, and still support "The match stays".
- The add-then-remove account agrees with the decision record's filed F2 text, which calls them "new constants" and says they "are deleted".

Note, not a finding: the decision record's rationale still says "shortest line unique to the gated fragment", which the description no longer claims. The review set that aside, and the record is not the fixer's to edit.

No further tool calls made.
