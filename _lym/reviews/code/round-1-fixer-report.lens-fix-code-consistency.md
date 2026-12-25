```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that F1's fix agrees with its surroundings and covers every place that states the Codex/Claude copy-parity rule.

Unchecked sets: none. F1 is the only finding, and I reran its search.

no findings

Tool calls (one failed on pathspec syntax, one retry):
1. `git grep` for statements of copy parity with `':!_lym'`: it failed. My context held no repository-wide search for the rule.
2. The same `git grep` with `':(exclude)_lym'`: it found the statements at `pattern/PATTERN-stencil-ownership.md:61` and `:105-106`, plus `internal/editdirective/doc.go:30`, which the review says already states the exception. No other hit states the rule. My context lacked this search.

I created no throwaway repositories.
