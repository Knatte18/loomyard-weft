```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens, meaning whether the change set still agrees with its surroundings.

**Findings**

1. **LOW**: `docs/research/speed/test-time-remeasure-2026-12-06/report.md:26` still says "the live rows that only provoked one end are gone".
   - The fixer restored the "a pytest tier that writes no JUnit file is no verdict" row in `internal/gatecli/farmattempt_integration_linux_test.go`.
   - That row only provokes one end (`EndNoResultsFile`), so a reader of the study now finds the sentence overstated.
   - The change description (`_lym/landing/summary.md`) was updated to say the row stays. The study text that cites the same cut was not.
   - `lym loom validate-description` checks only the change description, so it would not catch this.

Everything else I checked agrees:
- `docs/overview.md`, `pattern/PATTERN-leaf-packages.md`, `internal/farmcore/doc.go` and `internal/farmcore/attempt.go` name no dropped row.
- The summary's "What changes" bullets match the final test code.
  - The restored JUnit row is described as staying.
  - The .NET test is described as checking the command, run directory and discovered count.
  - The refusal row and the low-free-space row are still described as dropped, and the code agrees.
- The summary's setup column matches its own arithmetic: .NET is 59.9 − 0.8 − 18.6 = 40.5 s, and the shared flows are 58.5 − 57.0 ≈ 1.5 s.

**Tool calls**
1. A grep of `docs/research/speed/test-time-remeasure-2026-12-06/report.md`, `docs/research/README.md`, `docs/overview.md`, `pattern/PATTERN-leaf-packages.md`, `internal/farmcore/doc.go` and `internal/farmcore/attempt.go` for text naming the dropped JUnit or refusal rows. My context did not hold the docs.
2. A grep of `report.md` for cut, dropped and umask wording, to find the study's own description of the cut. My context did not hold the study.
3. A grep of `internal/farmcore/attempt.go`, `internal/farmcore/attempt_test.go`, `internal/farmcore/doc.go` and `pattern/PATTERN-leaf-packages.md` for "live", plus `report.md` lines 20–30. I wanted to see whether any of them describe live rows. My context did not hold them.

No throwaway repositories were created.
