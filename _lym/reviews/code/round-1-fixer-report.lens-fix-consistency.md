```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- The study preamble outcome and the index entry carry the same text, and the index entry still opens `Outcome: open;`. That is what `cmd/lym/researchpreamble_test.go` reads, and it takes only the first outcome line, so the added continuation lines do not disturb it.
- A search for `tierCounterLeaf` and `farm counts only` finds nothing left in any `.go` or `.md` file. The constant, the `farmBar` case and the `TestFarmBar` row were removed together.
- The remaining `nothing has yet acted on` outcomes belong to other studies, so they are not twins of this edit.

Throwaway repositories created: none.

Tool calls:
1. Grep of `cmd/lym/researchpreamble_test.go` for `outcome`: my context did not hold how the index outcome is parsed.
2. Grep for `tierCounterLeaf`, `farm counts only` and `nothing has yet acted on` across `.go` and `.md`, plus `git show --stat HEAD~2`: to find twins left stale and confirm what the docs commit touched.
