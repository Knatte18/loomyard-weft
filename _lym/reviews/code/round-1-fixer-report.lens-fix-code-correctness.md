```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the code the fixer changed.

**Findings**

1. **MEDIUM**: `pattern/PATTERN-research-preamble.md`, Enforcement ("for a list item that opens with a link but is not in the `- [name](path)` shape"), against `researchListLinkPattern` in `cmd/lym/researchpreamble_test.go`. The check does not refuse every such item, so some index entries are still skipped without a failure.
   - The pattern is `^\s*[-*] \[[^\]]*\]\(`. Traced by hand, these match neither it nor `researchEntryPattern`:
     - `+ [x](a.md)`
     - `1. [x](a.md)`
     - `-  [x](a.md)` (two spaces after the bullet)
     - `- [a [b]](x.md)` (nested brackets in the name)
   - Each produces no entry and no misshapen line, so its report goes unchecked and the test passes.
   - The `_lym/landing/summary.md` line "refuses an index entry out of the `- [name](path)` shape" overstates the check the same way.
   - Either widen the pattern (for example to any list marker and any run of spaces) or narrow both sentences to the `-`/`*` forms the check catches.

**No other findings in the changed code**
- **`linksAnotherFile`:** a `#anchor`-only target resolves to the directory and is refused. A self-link with an anchor is refused. A URL or a path that leaves the root makes `fs.Stat` fail before `info` is read.
- **`researchPreambleProblems`:** an `unknown` outcome is refused under every status. A missing `status` or `outcome` no longer advises writing `unknown`. A missing `date`, `commit` or `by` keeps that advice.
- **`parseResearchIndex`:** the changed signature compiled and passed in the gate run. The expected line numbers 5 and 6 in the new row are correct.
- **Tests:** the new and changed rows failed against the broken code in the red-check run, and the restore left `git diff` empty. Trimming at `: yaml: ` keeps exact comparison for every other row.
- **`TestDarnSpec`, the report passage and the `by` values:** the `by` values are valid plain YAML scalars, and the first gate run passed with them. I found nothing wrong in the other two.

I made no further tool calls and created no throwaway repository.
