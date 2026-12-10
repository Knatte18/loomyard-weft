```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F2, F4, F5, F6, F8, F9, F10, F11), as the fix-proposal lens.

no findings

- F2: 16,334 − 15,587 = 747, so the new preamble wording matches its own figures and the README entry.
- F4: the red-check at cap 323 reported exactly 324 call sites. That confirms the new cap and the 324 in the summary, report and README.
- F5: `DriftDepsAt` stays, and `export_test.go` keeps using both of its imports.
- F6(2): `recordedParentWorktree` (`internal/hubgeom/nearestlive.go:113`) reads `fabricengine.ReadOriginFor`, and `OrchChain` reads the hub's shortname. So "follows the pairs' origin records and the hub's shortname" holds.
- F8: two steps take hub copies of their own, and both match the new header wording:
  - `awaitRunOverOwnCopy` (`parkedrun_integration_test.go:167-172`) runs a step that "lands the dependency while it still must find it pending".
  - `awaitRecaptureSteps` (`aheadawait_integration_test.go:566`) builds its own `newAwaitHub` over a merge record.
- F9: `verbsStubClaudeEnv` is a package-level const, so the concatenation stays a const and the drift panic message still renders.
- F10: `pairHubShape` is `{Anchor: ".", Pairs: [TemplatePairSlug]}` (`hubfixture_helper_test.go:31`), and no step depended on the slug `task1`. The tier1 run passed.
- F11: no repository lint enforces subtest naming or the tier wording. The repository already names its tiers through `tiergate`, so restoring "Tier 1" and "tmux-tier" breaks no tooling-name rule. No `-run` filter or doc cites the CamelCase names.

Throwaway repositories created: none.

Tool calls:
- grep of `awaitRunOverOwnCopy` and `newAwaitHub` use in the await files, plus `recordedParentWorktree` in `hubgeom`: my context did not show which await steps take their own copy, nor what the chain's parent lookup reads.
