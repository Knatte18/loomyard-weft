```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the review proposals the fixer carried out as proposed: F1, F6 (D5 and D6 narrowing plus the standing-fake homes) and F7 (the `TestRun_RefusesBeforeSpawn` exemption).

1. **MEDIUM** — D6's new sentence that record-batch's "wiring and the guard stay held by `TestRecordBatchCmd_Envelope` … and `TestRecordBatchCmd_SecretPaths`", together with D3's deletion of `fakeGit`.
   - **Summary:** The proposal moves the secret-path guard out of the flows and puts the existing secret-path tests in its place. Only the CLI test survives D3, and it holds two of the guard's cases. The engine's tier0 `TestRecordBatch_SecretFileFailsBatch` holds the rest. It runs on `fakeGit`, which D3 deletes, and D2 has no row family for it. D7 then forbids deleting it.
   - **Evidence:** `internal/websterengine/recordbatch_test.go:1487-1520` is tier0 and builds `newRecordFixture`. It sets `fx.Git.added` (fakeGit). Its rows are `ShippedPattern`, `NeedsParentReport`, `CorrectnessFindingToo` and `NoSecretFile`. `internal/webstercli/secretpaths_test.go:21-40` has only `HubPatternFailsBatch` and `InvalidFabricYAMLRefused`.
   - **Why it matters:** Three rules have no home: the shipped `.env` pattern, failing even on a NEEDS_PARENT report, and failing ahead of a correctness finding. D2's families list no secret-path outcome. D7 says "A test whose rule no row or flow holds yet is not deleted until one does." So D3 deletes the test's fixture while D7 keeps the test, and a plan cannot meet both.
   - **Way out:** Either add a D2 row family for record-batch's secret-path outcome, or name the engine test as a standing fake next to `TestRun_RefusesBeforeSpawn`.

2. **LOW** — D5's bracket bullet: "accept-audit runs over seeded findings that name no contract file, so it reads no session transcript".
   - **Summary:** The narrowing (the fixer's own addition to the F6 proposal) drops accept-audit's contract-file path from the flow. The new list of removed steps does not name it, and no test is named as its home.
   - **Evidence:** `internal/websterengine/contractevidence.go:167-182` calls `loadRunWrites(engines, …)` only when a path is a contract file. D2's family "suspect-path evidence and audit acceptance" covers the choice. The wiring through transcripts is now in no flow and in no named standing-fake test, unlike the steps the new D5 paragraph lists.

Checked and no finding:
- The F6 proposal's re-check step is buildable without stand-ins. `RecheckFailedBatch` (`internal/websterengine/recheckbatch.go:38-90`) takes no `AuditEngines` and starts no strand, and its state can be seeded through `SaveState`.
- The F7 exemption leaves D3's tier0 `git_calls` 0 check intact, since `fakeGit` runs no git.

Tool calls:
- Read `internal/websterengine/recheckbatch.go:20-90`, because my context did not show whether the re-check step that F6 proposes needs audit engines or a starter.

No throwaway repositories created.
