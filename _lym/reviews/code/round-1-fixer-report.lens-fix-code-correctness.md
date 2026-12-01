Task: check the correctness of the F1 and F3 stencil edits (commit 15a019ea5) and the F2 summary edit. I made no tool calls and created no throwaway repository.

**Findings**

1. **LOW**: `burler-fix-self-check.md` step 3, the new line "remove `.scratch/gitcheck-<that lens>`".
   - It covers only the base path. A fork that creates a second repository at `.scratch/gitcheck-<lens>-<n>` and then dies leaves it behind.
   - The fixer cannot name `<n>` without a report, and `rm -r` on a glob is refused.
   - The edit therefore leaves a small residue of F3's litter.
   - Evidence: the fork lines now allow `.scratch/gitcheck-<lens>-<n>`, but the removal line names only `.scratch/gitcheck-<lens>`.
   - It is minor because the fork is told to remove its own repositories, and a second repository is rare.

**Checked, no defect**

- The edits add no `{{` markers, so the required markers listed in the stencil headers are unchanged.
- The stencil edits are text only and touch no signature, so no caller of the changed text can break.
- `lym gate test ./internal/burlerengine` passed with 743 passed and 0 failed, so no prompt-composition test pins the old "such as" wording.
- `summary.md` now says `rm -r`, which matches the stencils, and `lym loom validate-description` returned `ok: true`.
- The "two exceptions to the 'nothing else'" sentence in `burler-fix-self-check.md` matches the write-surface wording the review quotes from `fixScopeRules` (targets, lens reports and fixer-report, nothing else). It also mirrors `burler-cluster-fan.md:30-31`.

**Tool calls:** none.
