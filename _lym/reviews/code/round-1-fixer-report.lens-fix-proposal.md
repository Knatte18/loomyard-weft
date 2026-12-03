```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's own proposals that the fixer carried out.

Proposals challenged: F1, F2, F4, F5, F6, F7, F8, F9, F10, F12. F11 was fixed differently, so I left it out.

1. **MEDIUM: F9, `researchListLinkPattern` and the new `pattern/PATTERN-research-preamble.md` Enforcement line.**
   The PATTERN now says the check fails "a list item that opens with a link but is not in the `- [name](path)` shape".
   The pattern as proposed, `^\s*[-*] \[[^\]]*\]\(`, misses several such items:
   - `+ [x](a.md)`
   - `1. [x](a.md)`
   - `-  [x](a.md)` (two spaces after the bullet)
   - `- [a [b]](a.md)` (nested brackets in the name)

   Each matches neither pattern, so it is still skipped silently and its report goes unchecked, which is F9's own defect. The stated bound is wider than the code. This follows from reading the regex; I did not run these cases.

2. **LOW: F2, the first sentence of `contracts/stencils/darn/darn-fragment-report.md`.**
   "When the index … defines a report preamble, open the report with it: … a fenced `yaml` block of the study's `date`, `commit`, `by`, `status` and `outcome`" still hardcodes this repository's fields.
   A hub whose index defines a different preamble (other fields or other status words) meets the condition. The writer is then told both to open with "it" and to write these five fields with `status: open`, and the two conflict.
   The proposed condition covers only an index with no preamble.

I found no breakage in the other proposals:
- **F6:** for `outside-review-2026-12-03`, the index outcome is a shorter paraphrase of the preamble, so "may be shorter" holds there.
- **F10:** the `weaver on claude-sonnet-5-5` value agrees with the run's usage records shown in context, where every weaver session is that model.

Tool calls:
1. Read the `outside-review-2026-12-03` index line in `docs/research/README.md` and the report's preamble, to test F6's "may be shorter". My context held neither.
