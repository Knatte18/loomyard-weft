```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff to `internal/loomcli/smoke_recordseedresume_test.go`.

**Critical behaviours and the tests that pin them**

- **The two Record-Seed resume paths no longer depend on the host's Claude account registry.** Every verb in the test, and the driver it spawns, now runs in a home with a logged-in account. This behaviour broke before: the farm failure the board entry reports.
  - Pinned by `TestRecordSeedStuck_ResumeRunsDiscussion` itself, both subtests (`internal/loomcli/smoke_recordseedresume_test.go:60-130`).
  - On a host with no account, the old code fails that test 3 of 3, according to the decision record's added entry and `_lym/landing/summary.md:32`.
  - On a host with logged-in accounts the test also passes on the merge base. The decision record's added entry accepts this (`_lym/discussion/decision-record.md:35`), so it is no finding.
- **Resume reports "the run is already running" over a live driver, and spawns a Go driver over a stopped run.** The diff does not touch this production behaviour (`internal/loomcli/resume.go:125-167`). The same test's assertions still pin it at `smoke_recordseedresume_test.go:124-127`, unchanged.

**Other checks**

- **No new test and no narrow test.** The diff changes how the existing broad table-driven test runs its verbs. It adds no test function, no row and no assertion.
- **No check was loosened.** Every assertion is unchanged: the exit codes, the resume message and both `waitForCurrentProducer` waits. The verb timeout stays `lymVerbTimeout`, and the error still fails the test with `t.Fatalf`, as `runLymVerb` did (`smoke_helpers_test.go:254-261` against `smoke_recordseedresume_test.go:100-107`).
- **The tests still check what they say.** The test name and its doc comment (`smoke_recordseedresume_test.go:55-59`) describe the resume outcomes, and the assertions still check those outcomes.
- **No tautological test and no assertion on static prose.** The expected messages are literals (`smoke_recordseedresume_test.go:78, 84`).

**Findings**

None.

**Tool calls**

None. The manifest's context covered everything this lens needed.

**Throwaway repositories**

None created.
