Findings: none.

- F1 and F3 (stencil set): `burler-fix-self-check.md` and `burler-cluster-fan.md` are the only stencils with fork throwaway-repository rules. Both now say `rm -r` and the required `.scratch/gitcheck-<lens>` path, and both extend removal to a fork that returned no report. Both engines' `edit-directive.md` files mention such a repository only generically, with no `rm` or path claim.
- F2 (`rm -rf` sites): no `rm -rf` is left in `contracts/` or `_lym/landing/summary.md`. The remaining `rm -rf` hits are unrelated tests and comments.
- Unchecked: none.

Unchanged and not a finding: `summary.md:16` still says "a literal path such as `.scratch/gitcheck-<lens>`", while the stencils now make that path required. It is a description, not a rule, and F2 only asked for the `rm` fix.

No throwaway repositories created.

Tool calls:
1. `grep -rnE "rm -rf|gitcheck|throwaway repositor"` over `contracts`, `internal` and `_lym/landing`: to rerun the sets behind F1–F3, which my context lacked for files beyond the two stencils.
