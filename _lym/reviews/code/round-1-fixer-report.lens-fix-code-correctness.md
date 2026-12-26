```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix for F1, the one-line wording change at `contracts/stencils/landing/landing-fragment-earlier-facts.md:10`.

no findings

- **Flaky test's failure count found in a note:** line 8 allows it, and the new line 10 exempts it from the rule on figures.
- **A size or final test result found in an earlier description:** line 10 still sends it to the current tree and the run records.
- **Includers and tests:** both templates include the fragment unchanged. No code, signature or test changed, and the parent's search found no other copy of the old sentence.

Tool calls: none. No throwaway repository created.
