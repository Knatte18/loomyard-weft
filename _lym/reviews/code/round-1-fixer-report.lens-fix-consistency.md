Task: check the F1/F3 change set for consistency with its siblings.

No findings.

- The two engines' `edit-directive.md` line 20 only says a throwaway repository may live under `.scratch/`. It names no path, so the new required path `.scratch/gitcheck-<lens>` or `-<n>` does not contradict it.
- `cluster.go:153` and `doc.go:272` say forks may experiment on a throwaway repository, and `doc.go:272` adds "under `.scratch`". Neither names a path or a removal rule, so they still agree.
- The fixer's `burler-fix-self-check.md` and the handler's `burler-cluster-fan.md` now agree on four points:
  - Both give the same path form.
  - Both order the leftover removal with `rm -r`.
  - Both name the removal as an exception to the write surface's "nothing else".
  - Both extend the removal to a fork that returned no report.
- Minor, not worth a finding: only the base path `.scratch/gitcheck-<lens>` is removed for a fork with no report. A second repository (`-<n>`) cannot be removed by a literal path, and F3's fix asked for the same.

Tool calls:
1. `grep -rn "gitcheck\|throwaway repositor" contracts internal`, minus the two changed stencils: to find sibling files that mention the path or the removal rule, which my context lacked.

No throwaway repositories created.
