```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1, F3), under the fix-proposal lens.

1. **MEDIUM**: the new multi-project sentences in `internal/gatecli/doc.go` (dotnet paragraph) and in the `gate.tiers.<tier>.diff_only` line of `internal/gateslot/template.yaml`.
   - **Summary:** the reviewer's placement of the rule makes the following `--diff` sentence say something the code does not do.
   - **Evidence, `doc.go`:** "That change counts as one to a shared type, so its tiers stay whole and the call prints why." is now followed directly by "A `--diff` call is the computed form, so it keeps that form's rule and runs such a tier whole."
   - **Evidence, template:** the new clause "…keeps its tiers whole" is directly followed by "(a --diff call takes the computed scope's rule instead, under which those scopers run such a tier without shared_build whole)".
   - **What goes wrong:** "such a tier" meant a tier whose share selects no test. A reader now takes it to mean that a `--diff` call also keeps a multi-project change whole.
   - **What the code does:** a `--diff` call goes through `diffScopeByDir`, not `narrowTiersByDir`, so it narrows to the selected classes in every project.
   - **Fix:** move the multi-project sentence after the `--diff` sentence or parenthetical, or make the latter name the empty share.

2. **LOW**: `_lym/landing/summary.md`, the new Design decisions text and the "With this, the hub in question…" paragraph.
   - **Missing bound:** Finalize's `--diff` call does not apply the multi-project rule, as the reviewer's own proposal leaves it. The summary states a Bound for `--diff` only for the empty share, so a shared-type change can still land narrowed through that call without the summary saying so.
   - **Stale paragraph:** it still lists only a project-file change and a high-risk path as what keeps tier1 whole, and omits a change reaching two test projects.

F3's proposal (full key names): no breaking case found.

I made no further tool calls and created no throwaway repositories.
