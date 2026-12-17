```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens over this amendment (510bd5f26, d0aa245a4, and how merge a669bcb94 resolved its conflicts).

**Changes and the set each one affects**

1. **cleanupcli signature change** (`primeSegments`, `segmentsOver`, the new `commandSweepingTemp`, `tempSweep`, `sweepUserTemp`).
   - Callers: `Command()` and `cli.go`'s RunE, plus `TestPrimeSegments` and both verb tests. No caller outside `internal/cleanupcli` (grep). All covered.
   - `doc.go` describes the temp segment at lines 55–57. Production behaviour is unchanged, so it is still accurate. Covered.
   - PATTERN-test-only-code: `commandSweepingTemp` and `sweepUserTemp` are reachable from `Command()`, and `sweepNoTemp` is in a `_test.go` file. Covered.
   - PATTERN-lym-files: the temp root is still reached only through `lymtemp`. Covered.
   - The `cleanup_integration_test.go` file header is **not covered**; see finding F1.
   - `docs/research/speed/**` and `docs/research/gate/septim-gate-measure.md` name the verb test, but they are measurement reports, which are exempt. Not a finding.
   - Commit trailers: the two `Loosened-Check:` trailers name both verb tests and give an observed error as the cause. `TestPrimeSegments` never ran the temp segment, so it needs no trailer. There is no `Pattern-Departure:` trailer, and none is needed, since no PATTERN entry is crossed.

2. **tendercli test fold** (deletes `stopped_integration_test.go`; `startParentOrch`, `unlandedPair` and the assertions move into `cli_test.go`).
   - Nothing outside the file references the deleted file or `TestReviveAndTell_MailsTheOrchAboveTheRun`. Grep finds no `_lym`-external hits.
   - The `cli_test.go` file header gains the creel daemon lines, and its non-parallel note still holds. Covered.
   - Speed research docs name `TestPauseAndResume_WriteLiftAndRefuseOverTheHub`, but they are measurement reports, which are exempt.
   - `summary.md`'s design-decisions bullet names the fold correctly. Covered.

3. **Merge a669bcb94, research docs.** `README.md` (lines 397–404) and the report's `outcome:` preamble keep both sides' lines in the same order and with the same wording. PATTERN-research-preamble requires the preamble and the index entry to agree, and they do. Covered.

**Findings**

- **F1.** Severity LOW, class consistency.
  - Location: `internal/cleanupcli/cleanup_integration_test.go:1-2`.
  - Summary: the file header still says the file drives "lym cleanup" over a hub "seeded with one leftover for every segment". Since 510bd5f26, both tests drive `commandSweepingTemp(sweepNoTemp)`, so the temp segment has no leftover and sweeps nothing. The header no longer describes what the file checks.
  - Evidence: header at `cleanup_integration_test.go:1-2`; stand-in sweep at `cleanup_integration_test.go:58-63`, used at lines 172 and 455.
  - Fix: name the stand-in temp sweep in the header, and narrow "every segment" to every segment but temp.

Tool calls:
1. Grep for callers of the changed cleanupcli symbols outside the package, references to the deleted tendercli test file and test, and the temp wording in `doc.go`. Needed to establish the affected set beyond the files the manifest read.
2. Grep for every reference to the two host tests by name, and `doc.go` lines 50–60. Needed for docs, fixtures and baselines naming the changed tests, and the `doc.go` temp text in full.
3. Headers of `cleanup_integration_test.go` and cleanupcli's `cli_test.go`. The manifest had not read these file headers.

I created no throwaway repository.
