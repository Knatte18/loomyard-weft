```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings (fix-consistency lens).

**LOW: the change description is stale against F2 and F3.** Changed text: the `cost-runs` rule in `internal/raddleparser/check.go#costLines`, the spec's `cost-runs` line, the stencil's `cost.line` bullet, and the orch approval sentence.
- `_lym/landing/summary.md:10` still says `cost-runs` "refuses a proposal whose `cost.line` states no `<N> runs` equal to its number of parts". The check now reads only the first `<N> runs`.
- `_lym/landing/summary.md:21` says "state in `cost.line` the run count", where the stencil now says the run count comes first.
- `_lym/landing/summary.md:23` says only that the orch's split approval "names such merges". It does not mention the added weighing of the run count, the per-run cost and `parts_reason`.
- `_lym/landing/summary.md:33` lists the `TestCheck` rows and leaves out the new row `ProposalCostLineMisstatesTheRunCountBeforeACellsSampleCount`.

**LOW: the spec's `parts_reason` key does not mention the stencil's new size-cut reason (F1).** Changed text: the stencil's `File at most three parts.` bullet, which now says "Chained darns the size cut forces count toward the bound, so such a split past three states in `parts_reason` that its parts are cut by size."
- `contracts/specs/raddle-proposal-spec.md:38-39` still defines `parts_reason` only as "for each part past the third, why it cannot merge into another".
- A size cut is arguably such a reason, so the two do not contradict each other. But the spec, which the stencil calls authoritative, gives no hint of the size-cut form.
- The orch text at `contracts/orchrole/orch-role.md:247-249` has the same per-part framing.

Checked and consistent:
- `internal/raddleparser/doc.go:23` ("misstates the run count") still holds.
- In the spec example `cost.line` at `contracts/specs/raddle-proposal-spec.md:179`, the first figure is "1 run", so it still passes the first-match rule.
- Every fixture's cost line opens with its run count.

I created no throwaway repositories.

Tool calls:
1. `grep` across `.md` and `.go` for `cost-runs`, run count, `<N> runs`, eight packages and `parts_reason`, to find twins outside the files already in context.
2. `sed` of spec lines 36-42 and `grep` of `_lym/landing/summary.md`. Context held neither the spec's `parts_reason` definition nor the change description.
