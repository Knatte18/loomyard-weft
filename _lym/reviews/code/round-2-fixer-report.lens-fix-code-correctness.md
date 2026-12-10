```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness lens: checking the correctness of the F1 change set (commit `4ac4b5a79`).

no findings

The change touches docs only: one line added to the folded `outcome: >-` scalar in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`, and one clause added to the `Outcome:` line at `docs/research/README.md:473`. No function, branch or test changed.
- **report.md:** the new line has the same two-space indent as the other lines of the folded block, so the YAML still parses as one string, and the figures are unchanged.
- **README.md:** the inserted clause keeps the `; ranks 1 to 6 are not built here.` tail, so the line still reads as one sentence.
- **Readers of these lines:** no Go code under `internal/darnengine` reads the `outcome` key or an `Outcome:` line, so no caller depends on the changed text.

I created no throwaway repositories.

Tool calls:
1. `git show HEAD --stat` and a grep for Go code under `internal` and `cmd` that references `docs/research`. My context lacked the commit's file list and which code reads these docs.
2. A grep of `internal/darnengine/*.go` for `outcome` and `Outcome:`. My context lacked whether that code parses the edited lines.
