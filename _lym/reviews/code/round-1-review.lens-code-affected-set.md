```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

Per change, the set I found:

1. **Deleted `TestCleanupVerb_ScratchSegmentSweepsTheAnchorOfASubpathHub`.**
   - No live test, fixture or rule document refers to the deleted test.
   - It is still named only in measurement records under `docs/research/speed/` (`redundancy-candidates-survey-2026-11-16/.../internal_cleanupcli.json:1`, `test-time-measure-2026-11-27/report.md:200` and `calls.tsv:224`, `test-time-remeasure-2026-12-06/report.md:307`, `packages.tsv:42` and `calls.tsv:253`). These are dated snapshots of past runs, which prose's measurement-report exception admits, so they need no change.
   - Package test count: it drops from 6 to 5, which is under the merge base, so the test-count ratchet of PATTERN-test-speed holds. Covered.
2. **Main flow switched to `Shape{Anchor: "backend"}` and runs from the anchor (`anchor`, `pairAnchor`).**
   - The `hubforge` shape registry is untouched. A shape this package no longer uses stays registered for other users, so nothing goes stale.
   - The package doc `internal/cleanupcli/doc.go:51` and `:64-65` already describe the logs and scratch sweeps at "the prime's anchor", so it agrees with the change. Covered.
   - The file header (`cleanup_integration_test.go:1-3`) still holds: one hubforge hub, a stand-in temp sweep. Covered.
   - The `testmain_test.go` header speaks of "the hub-backed integration test", in the singular, which is now exact. Covered.
   - `docs/benchmarks/test-package-cost-ranking.md:63` still lists 640/638 for `internal/cleanupcli`. That is a ranking snapshot, the board entry does not ask for a re-rank, and the change description says the baseline is not edited here. Covered.
3. **New doc comment on the flow test, and the comment above `pairAnchor`.**
   - Both state the subpath anchor's purpose without leaning on another named symbol, which the scribe comment rules ask for. No end-of-line comment. Covered.
4. **Commit message (5fd0ee16).**
   - It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and needs none: the deleted test's rules (link before, unchanged target after, aged child removed at the anchor) are all asserted at lines 144, 336-340 and 344 of the flow.
   - Its claim that two differently shaped hubs built two templates holds: `templateFor` caches per shape registration (`internal/hubforge/template.go:112-120` and `:185`).
5. **Declared PATTERN changes.** The directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing to land.

**Findings:** none.

Tool calls:
- A grep for both test names across the repository, and for `cleanupcli` in `docs`, `PATTERN.md` and `pattern/`. My context held no search for references outside the package.
- A grep of `internal/cleanupcli/doc.go` for test, subpath and anchor wording, and of hubforge and testkit for `cleanupcli`. My context had not read the package doc or checked fixtures for package-specific shapes.

I created no throwaway repositories.
