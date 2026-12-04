```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun each finding's set search and check the fix covers every member.

- **F1, F3 (signature change to `failedTestsRun`, `failedTestsProbe`, `repeatsFailure`, `gateChainCommit`):** every call site is updated. `finalize_batch.go:284` passes `testsProbe{}`, `:328` passes the probe, and `verifygate.go:426` discards the new tests return. The test callers at `verifygate_test.go:624` and `:683` match the new signatures. No other caller exists in the repository.
- **F4 (the stale "whole verify never runs" clause):** a repo-wide grep for the old clause finds none left in `.go` or `.md` files. `doc.go` and the `rerunTestFailure` comment both carry the new wording.
- **F5 (the stale rerun description):** `pattern/PATTERN-gate-slot.md:138` still opens with "A Finalize gate failure whose report lists tier and guard runs alone reruns once...", but the new following line states the exception, so it is consistent. The only other rerun site, `internal/websterengine/verifygate.go`, is a separate gate whose rerun was not part of this change.
- **Unchecked:** F2 and F6. F2 is not a set premise and the fixer is deferring it. F6 is a single test.

I created no throwaway repositories.

Tool calls:
1. Grep for callers of the changed functions and for the stale phrases, which are the sets behind F1, F3, F4 and F5; the context did not hold a repo-wide search.
2. Grep for the other rerun descriptions in `PATTERN-landing.md` and `internal/websterengine/verifygate.go`, to see whether F5's premise reached another site.
