```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set agrees with the code and docs around it, and that each finding about a set of sites covered every site (fix-code-consistency lens).

Unchecked sets: none.

no findings

- F4/F5: I searched for every `Inherited(` caller and every doc of the inheritance rule. The `gatecli` Inheritance section (doc.go:539-548) and `Pool.Inherited`'s doc (pool.go:483) already state the ancestor-only rule. Two lines still say "enclosing" gate run: `run.go:534` (the `inherited` field) and `holdBuildSlot`'s doc in redfirstcheckout.go. An enclosing run is an ancestor, so both still agree with the new rule.
- F3: I searched for every statement of `gate.build.timeout_min`. doc.go:338, :355 and :616 and docs/dotnet-hub.md:106/:124 describe when the build's timeout starts counting, or the farm case. None of them states the slot hold bound, so none disagrees with the new rerun sentence. build.go:42 agrees with "Each build run is under its own".
- F1: the only references to the study are its preamble and the README index entry, and the fix changed both. The five slugs match the commits on the branch.
- F2: the new helper keeps `LYM_GATE_SLOT` on purpose and drops GOFLAGS, the hold flag, the descendant flag and the record path, which matches how `startGate` handles them. The old sibling assertions are still in the merged subtest.

Throwaway repositories created: none.

Tool calls:
1. grep for inheritance-rule docs and `Inherited(` callers: my context had only the review's named sites, not the full set.
2. grep for `build.timeout_min` statements and references to the study: same reason, for the F3 and F1 sets.
3. read doc.go:335-357 and :537-552, and redfirstcheckout.go:380-396: these sibling spans were not in my context.
