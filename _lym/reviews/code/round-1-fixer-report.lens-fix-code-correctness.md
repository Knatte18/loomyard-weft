```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of this round's changes and whether the added test rows fail when their defect is present.

**Findings:** no findings.

- **New `jobPhraseRows` entries:** all four failed in the deliberate break run, one error per row. The same gate passed `./contracts/stencils` with the real texts, so no owner trips its own row.
- **Owner keys:** `orch-role-review-request` and `orch-role-findings` match the `orch-` plus file name keying in `fixedStencilTexts`. The two spec rows use `specs.LoomRunCallsSpecName`.
- **Callers and assertions:** no Go file under `internal/` or `contracts/` quotes the sentences the fix replaced, so no test asserts the old wording. The fix changed no signature or function.

Tool calls:
- One `grep` for the replaced sentences and the run-post stencil name across `internal/` and `contracts/` Go files. My context did not show which tests assert that wording.
