```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1/F2 fixes cover every site of the "critical" definition and the critical-case missing-test finding.

No findings.

- **F1 (definition of critical):** every site now ends the definition with "or corrupts a record or run state". Those sites are `pattern/PATTERN-test-speed.md:290`, `loom-rubric-code-review.md:142`, `loom-rubric-plan-review.md:99`, `loom-rubric-discussion-review.md:29` and `burler-fix-check-rubric.md:24`. A repo-wide grep for "refused step" in `.md`, `.yaml` and `.go` files found no leftover "lets a refused step through". The remaining hits are unrelated Go code comments and tests.
- **F2 (never-BLOCKING cap):** the critical-case missing-test finding carries the cap at each site that raises it. These are `loom-rubric-code-review.md:153-154`, `loom-rubric-plan-review.md:99` and `:169`, and `loom-rubric-discussion-review.md:29`. `loom-rubric-discussion-review.md:64` only points a fix at the broad test, so it needs no cap. `burler-fix-check-rubric.md:22-24` is the fixer-side rubric, outside F2's named set.
- **Unchecked:** F3, F4, F5 and F6 are single-site findings, not sets, so I did not run searches for them.

Tool calls:
1. `Grep` for "guards something critical|loses data": the tool was not available in this session, so it returned an error.
2. `grep -rnE` over `.md`, `.yaml` and `.go` files for "guards something critical|loses data|refused step": my context lacked any repo-wide search for further sites.

I created no throwaway repositories.
