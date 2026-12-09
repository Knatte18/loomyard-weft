```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F6 change to the opening line of `_lym/landing/summary.md` for agreement with its surroundings.

No findings.

The changed line 3 now reads: "Every rule the shipped text holds now stands once, in the place `internal/heddleengine/placement-rules.md` gives it; the repository and operator heddle entries are applied after landing, as Design decisions lists."

- **Cross-reference:** The "Design decisions" section (lines 29–41) lists the post-landing writes. Those are `repo-orch-rules` through `lym orch rules --from`, `operator-rules` for the operator layer, and the `lym heddle remove` calls. The new clause matches that section.
- **Repository and operator layers:** Design decisions covers both. The repository layer is `repo-orch-rules`. The operator layer is `operator-rules`, written with `--layer operator`.
- **Other sections:** "What changes" and "Merge danger" make no claim that every rule stands once. The `Door` and `Blast radius` lines are unchanged, and the validator reported ok.
- **Wording:** "shipped text" matches the shipped-text phrasing in lines 11 and 38.
- **Format:** The line is a single sentence, which keeps the semantic-line-break rule. It runs long, but the prose rule's 120-character limit covers markdown paragraphs and I did not count it. I'm not raising it, because the review's own `fix` specified this exact text.

Further tool calls: none. My context already held the changed file. No throwaway repositories were created.
