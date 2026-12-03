```yaml
lens: code-affected-set
outcome: reported
```

**Per change: affected set, covered or not**

1. New `newRunsFixture` / `runsHubRegistration` (runshub_helper_test.go).
   - Callers: `newQueueHub`, landlocally, parentpush, finalize_queue tests — all updated; consistent with `parentFixture` fields (`branch`, `branches`); the board entries match the non-beam `addRun` shape (parentpush_integration_test.go:73). Covered.
   - Rule: PATTERN-test-isolation background (pattern/PATTERN-test-isolation.md:234-243) — a registered template is "a package-level `hubforge.Registration`". The diff builds registrations lazily in a map. **Not covered (finding 1).**
   - hubforge `Registration.Build` contract (internal/hubforge/template.go:71-81): Build captures per-registration data only, uses no TB TempDir/Cleanup, and pushes no board commit; `AddPair` already runs in template builds for Base.Pairs. Covered.
   - Identity by address: the map returns a stable pointer per key, and the keys are unique per start state. Covered.
2. `newQueueHub` switched to templates — its doc comment at finalize_queue_integration_test.go:62 ("one worked task pair per slug") still holds. Covered.
3. Removed/renamed tests (`TestMemberPairs_…`, `TestDecisionReceivers_…`, `TestDecisionParent_…`, `TestCommitRunRecord_…`, the deleted subtests, `requireWithoutTwo`). Outside the diff, the old names appear only in docs/research/speed/** measurement reports (exempt as measurement reports). No PATTERN, pattern, spec, stencil or doc references. Covered.
4. `batch` helper in `TestFinalizeQueue_LeavesOutAMember` — still used by `ALeaderThroughAPullRequestTakesNoMember` (finalize_queue_integration_test.go:1821). Covered.
5. Commit messages/departures — neither commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No departure is explained (relevant to finding 1). The answer key asks for no bug fix, so no Root-Cause is needed. An assertion was removed without a trailer (finding 2).
6. Declared PATTERN changes — the directive declares none, and the diff touches no PATTERN.md or pattern/ file. Nothing to land.
7. Stencil wording — the diff changes no stencil. N/A.

**Findings**

- BLOCKING · design · `internal/loomcli/runshub_helper_test.go:25-61` — PATTERN-test-isolation requires a registered hub template to be a package-level `hubforge.Registration`. The diff instead creates registrations on demand, in a mutex-guarded map keyed by slug list and worked flag.
  - Evidence: pattern/PATTERN-test-isolation.md:234-235 ("is a registered template: a package-level `hubforge.Registration` of a key, a base shape and a build function"). internal/hubforge/template.go:62 ("a test package declares once, as a package-level value"). The diff has `runsHubRegistrations = map[runsHubKey]*hubforge.Registration{}` and builds `&amp;hubforge.Registration{…}` inside `runsHubRegistration`.
  - The behaviour is equivalent, since each key keeps a stable address, but under the prompt's constraint rule this is a literal violation.
  - Fix: declare package-level registrations for each start state used, or carry a `Pattern-Departure:` trailer with a declared change.
- MEDIUM · consistency · `internal/loomcli/finalize_queue_integration_test.go:1086-1097` (base; deleted `ABatchOfTwoRunsNamesEachRunsOwnChainCommit`) — The assertion `q.requireRow("two", q.wantRow("two", q.rev("HEAD")))`, which pinned the index row of the batch member whose commit is the chain's tip, is removed. No other test still holds it, and no commit carries a `Loosened-Check:` trailer for it.
  - Evidence: deletion at diff part1 lines 66-76. Across the package, the only remaining `requireRow` calls on a batch member are for one and two at :1204-1205 of the merged three-run test, where two is HEAD~1, not the tip (grep requireRow).
  - The change description lists the gap, but a description is not the trailer the rubric requires.

Tool calls:
1. Grep for removed test/helper names across the repo — needed to find docs, specs or rule files naming them, which my context did not hold.
2. Same grep narrowed (excluding docs/research), plus references to the new names and the `batch` helper — needed to tell measurement reports from live references.
3. Read pattern/PATTERN-test-isolation.md and pattern/PATTERN-test-speed.md at the hubforge registration rules — the background files were not yet in context.

No throwaway repositories created.
