```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map the diff's changes to the Goal points in the decision record and flag any change with no Goal point behind it, or any Goal point no change builds.

**Decisions.** The answer key is the decision record alone. Its `## Goal` has these points, and the record has no `Added after Discussion` entries:
- **G1:** decide the pattern: either a test-support writer of the run's pull-request record that a view test may reach, or a `landingshed` export of one.
- **G2:** seed a run at PR-Review in `TestListHubs` and assert its A5 line on the inbox panel. Together with the Goal's first paragraph, this means the test covers `readPullRequest`'s PR-Review gate, its AwaitsWord filter and its record paths.

**Per change:**
- **C1.** `internal/testkit/prkit/record.go` (new `RecordSeed`, `SeedRecord`) and the paragraph added to `internal/testkit/prkit/doc.go`. Traces to G1: it is the test-support writer route.
- **C2.** `pattern/PATTERN-github-auth.md`: the rule's "the rule holds for tests too" clause, and the new bullet naming `prkit`'s record seed as the route for a package that reads the record through `landingshed`. Traces to G1, which asks for "a decision on the pattern". The tests clause writes down the premise G1 states ("bars viewcli, tests included").
- **C3.** `cmd/lym/ghguard_test.go`: the `prkit` allowlist reason gains the record seed. Forced by C1, since the entry's reason would otherwise be stale.
- **C4.** `internal/viewcli/hubs_test.go`:
  - The `seedRun` split out of `seedHaltedRun`, and `seedHaltedRun` now returning the pair. Forced by G2: it lets the test seed a second run at a chosen row.
  - Seeding the review run at `loomshed.NamePRReview` with a record #7, and asserting the inbox panel's item. Traces to G2 (the A5 line) and G2's record-paths part.
  - Seeding record #6 on the halted run at Code-Review, and asserting "pull request #6" is absent. Traces to G2's PR-Review gate part.
  - Rewriting the record with `ReviewEnded` and asserting #7 is absent. Traces to G2's AwaitsWord filter part.
  - The inbox count going from 1 to 2. Forced by the added item.
  - The import of `prkit`. Forced by C1 and C4.

**Per decision:**
- **G1:** built by C1 and C2, with C3 forced by C1.
- **G2:** built by C4.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

No tool calls made. No throwaway repository created.
