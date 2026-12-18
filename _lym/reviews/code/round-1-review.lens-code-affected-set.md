```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I traced what reads, asserts or describes it, and checked whether the diff leaves any of that wrong.

**Per-change affected set**

1. **`recordleak_integration_test.go` deleted; `commitPrimeBattenRecords` moved into `lifecycle_integration_test.go`.**
   - Callers: the merged SeedChild step only (`lifecycle_integration_test.go:513`). Covered.
   - File header of `lifecycle_integration_test.go:6` is rewritten to name the merged step. Covered.
   - No test list, ratchet or code file outside `docs/research` names the deleted file or its steps.
   - The old names survive only in `docs/research/speed/batten-start-2026-10-18/report.md:21,42-43,60-61` and in the research `calls.tsv` files. Those are measurement reports, which are exempt. Covered.
2. **SeedChild group renamed and merged** (`SeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords`, `SeedChild_RunSettingTheLocalLayerClosesStandsItStuck`; `RealReadStatus_*` removed).
   - Group table at `lifecycle_integration_test.go:362-366` and the file header. Covered.
   - Searched for stale names outside research data: none. Covered.
   - The `testtiming:keep` note on `TestBattenIntegration_Rows` (`:352`) names the start-cost step, which is untouched. Covered.
3. **`setRunSettings` helper extracted.** Its two callers (`:512`, `:494`) are both in the diff. Covered.
4. **FourRowRun runs once (darn); `fourRowRunForRecipe` removed.**
   - No remaining reference to `fourRowRunForRecipe` or to the `/tapestry` and `/darn` subtest names. Covered.
5. **Beam-fork test.**
   - Board slugs `m` and `crashed` removed; the `seedBeamBoard` doc (`beamfork_integration_test.go:26`) is updated to "armed, late and left". Covered.
   - The `primeName` variable is removed along with its only use. Covered.
   - The function doc (`:71-80`) matches the subtests. Covered, apart from the subtest comment in the finding below.
   - `beamForkParent` (`beamfork.go:22-24`) is called from the test with an origin-probe stub. Its signature is unchanged, so no other caller is affected.
6. **Census record** (`docs/research/test-git-call-sources.md` preamble and `docs/research/README.md:580` index entry).
   - PATTERN-research-preamble (`pattern/PATTERN-research-preamble.md`): the preamble and index entry both change in the same diff, the status stays `open` and the index outcome opens with "open". The rest of the report is untouched (body lines 158-161 keep the study's own measured figures). Covered.
   - The figures 587→381, 553→242, 480→245 and 8,476 against 9,300 on `9c7c8085e` agree across preamble, index, commit `84280b8fd`'s message and `_lym/landing/summary.md`.
   - The census file in the worktree's `.lym/scratch` holds 8,476 git start events, matching the package total.
   - The before figures come from `9c7c8085e`, as the record's parent decision asks.
   - Covered.
7. **Commit messages and departures.**
   - Commit `01404aaf9` carries a `Loosened-Check:` trailer naming `TaskOfAGroupingProjectForksFromThePrime`. Its cause is a measured figure: the census counted 587 code git processes over the test's six creates.
   - No `Pattern-Departure:` trailer is present, and none is needed: no PATTERN entry is touched or departed from.
   - Covered.
8. **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

- **LOW · consistency** · `internal/battencli/beamfork_integration_test.go:198`
  The comment above `TaskOfAGroupingProjectForksFromThePrime` reads "A pair forked from the prime is made by every other create test". Within this test that is false: every other create subtest forks from the beam `b` (`armed` at `:140`, `inner` at `:174`, `late`) or is refused (`left`, `orphan`), so none makes a prime-forked pair. The premise holds only package-wide; `_lym/landing/summary.md:14` says "Every other create test in the package". The comment should name where a prime-forked pair is made (other tests in the package, such as the Rows create flows) rather than claim it for the test it sits in.
  Evidence: `beamfork_integration_test.go:128-207`; `_lym/landing/summary.md:14`.

Tool calls:
1. Grep for the removed step, subtest and file names outside `.git`, `.lym` and `_lym`, plus the study preamble. The manifest's earlier grep covered only `internal`, `docs` and `cmd`, and did not include the preamble text.
2. Grep of the study body for the folded tests' names, and a read of `pattern/PATTERN-research-preamble.md`. The manifest held neither the body figures nor the preamble rule.

I created no throwaway repositories.
