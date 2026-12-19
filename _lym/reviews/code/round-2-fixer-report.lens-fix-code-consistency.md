```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change (one added sentence pair under `## To check` in `_lym/landing/summary.md`) agrees with its surroundings and covers its sets.

**Unchecked sets:** none. F1's set is the sites that state the figures: `docs/research/test-git-call-sources.md:29`, `docs/research/README.md:598` and `_lym/landing/summary.md`. The figures are unchanged, so the three still agree. The added "about seven git processes" matches `test-git-call-sources.md:102`, and the amend plus push in `commitRelocatedBinding`.

**Findings:**

- **LOW**
  - **Changed text:** the added bullet in `_lym/landing/summary.md`, under `## To check`.
  - **Summary:** it puts two sentences on one physical line, and the second sentence alone is longer than 120 characters.
  - **Evidence:** the bullet reads "Half is 4,238 or less. A hub copy costs about seven git processes, so merging the tests that still copy a hub of their own does not close that gap." The prose rule asks for one sentence per line, each under 120 characters.

**Further tool calls:**

- One `grep` for the figures over `docs`, `pattern`, `internal/battencli` and `_lym/landing`, to find any site stating them that the context did not show.
