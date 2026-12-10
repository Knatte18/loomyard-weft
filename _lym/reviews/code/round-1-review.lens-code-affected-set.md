```yaml
lens: code-affected-set
outcome: reported
```

The affected set of each change the diff makes:

- **Deleted tier1 test files and test names** (riskbudget, ownercheck, circling, … `TestCommitStatusSeam_Real`, `TestWiredCommitStatus_*`). Old names still appear only in research reports and `docs/benchmarks/test-redundancy.md:1471`. Those are dated measurement records, exempt from the rule. Covered.
- **The `PairHubShape` export removed from `export_test.go`.** Its only user was `ownercheck_integration_test.go`, which is deleted. Covered. The same move leaves three re-exports with no user; see F1.
- **`ownercheck` and `driftwiring` moved from package `loomcli_test` into package `loomcli`.** This leaves `DriftDepsAt`, `OwnerVerdict` and `RunOwnerVerdict` without callers. Not covered (F1).
- **The raddle filing rows moved onto the records hub.** This removes the only caller of `forgeRaddleRun`. Not covered (F2).
- **`TestRecapture` moved into the await test, over a hub copy of its own.** The file header of `aheadawait_integration_test.go` still says each test shares one hub. Not covered (F3).
- **`parkedrun_integration_test.go`, now using `awaitParkedGotoCases`.** Its header still says it "reuses the hub fixtures of aheadawait_integration_test.go". Still true. Covered.
- **The builder count moved into scankit.** `fabricengine/builderbudget_test.go` and the new loomcli cap test are the only callers. The scankit package doc is updated. PATTERN-test-isolation (shared support in one testkit kit) and PATTERN-test-only-code (testkit allowed) both hold. No pattern doc or CLAUDE.md names the old `builderCalls`. Covered.
- **The `verbsStubClaudeEnv` constant ("LYM_SHUTTLE_CLAUDE").** The same file still spells the literal at `smoke_helpers_test.go:196` (`const binaryValue = "binary: ${env:LYM_SHUTTLE_CLAUDE:-}"`). Not covered (F4).
- **`writeStatusFile`, `writeTestFile`, `atoiOrFail`, `writeConfigFile` and the other helpers moved to new files.** Each is still defined once, since the package compiles. Covered.
- **Commit messages.** No commit names which of D1 to D10 it carries. No `Pattern-Departure:` trailers. The scankit move is recorded in 9d5890847. One claim in 61ae7bc0e is wrong (F5).
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Stencil wording:** the diff changes no stencil.

**F1** — LOW, design
- Location: `internal/loomcli/export_test.go:10-12` and `:29-33`.
- Summary: `DriftDepsAt`, `OwnerVerdict` and `RunOwnerVerdict` lost their only users when the drift and owner tests moved into package `loomcli`. The diff edited this file and left them as dead re-exports. The file doc still says it serves "the loomcli_test files over a forged hub".
- Evidence: grep of `internal/` finds no user of `DriftDepsAt` or `loomcli.RunOwnerVerdict` (only battenshed's own `OwnerVerdict`). The deleted users are `ownercheck_integration_test.go` and `driftwiring_integration_test.go` (diff part 2 and part 3).

**F2** — LOW, design
- Location: `internal/loomcli/readsfamily_pairhub_test.go:191-203`, `forgeRaddleRun`.
- Summary: its only caller was `TestRaddleRunFiling`, now `recordsRaddleRunFilingSteps` over the shared hub. The helper is dead, and its `hubforge.CopyHub` call site still counts toward the 325 cap.
- Evidence: grep of `internal/loomcli` finds only the definition and its doc comment. The rows now use the hub directly (`recordsfamily_pairhub_test.go:613-673`).

**F3** — LOW, consistency
- Location: `internal/loomcli/aheadawait_integration_test.go:16`.
- Summary: the header says "Each test shares one hub over its steps". `TestAwait_AheadAwaitParksMergesAndSettlesOverARealHub` now runs `DriftRecaptureAfterTheMerge` over a hub copy of its own. `TestAwait_ParkedRunMergesTheParentOnceItsDependencyLands` takes copies of its own through `awaitRunOverOwnCopy`.
- Evidence: diff part 1, lines 16, 211 and 227-228; diff part 6, lines 135-140.

**F4** — LOW, consistency
- Location: `internal/loomcli/smoke_helpers_test.go:196`.
- Summary: the diff adds the named constant `verbsStubClaudeEnv = "LYM_SHUTTLE_CLAUDE"` at line 114 and builds `"${env:" + verbsStubClaudeEnv + ":-}"` from it. The same file keeps the hand-spelled literal at line 196. That is a second spelling of a name that can go stale (PATTERN-code-conventions).
- Evidence: the grep output listing lines 114 and 196.

**F5** — LOW, consistency
- Location: commit 61ae7bc0e, message body.
- Summary: the message says "three pairs of small ones over one hub shape share a test". The diff merges one pair (stale-stamp and entry labels, into `TestWiring_SerialSeamsOverAPairHub`) and one triple (approve, seed and finished-run, into `TestRecordsFamily_BoardSkipSeamsStoreSeedAndFinishTheRecords`). `summary.md` describes it correctly.
- Evidence: `git log` output; `wiringfamily_serial_test.go:585`; `recordsfamily_serial_test.go:38`.

No throwaway repositories were created.

Tool calls:
1. Grep of the repo for deleted test file names and test names: the manifest held no search of docs, pattern files or other packages.
2. Grep inside `wiring_commitstatus_test.go` and `test-redundancy.md`, and of `pattern/`, `PATTERN.md` and `CLAUDE.md` for builder-cap and loomcli mentions: to classify the hits of call 1 and check the rule documents.
3. Grep for the stray hits in two Go files, and for other files naming `builderbudget`: to confirm the hits of call 1 were self-references.
4. Headers of `parkedrun_integration_test.go` and `wiring_commitstatus_test.go`, and the `seedStencilCopies` region of `hubfixture_helper_test.go`: these untouched files describe what moved.
5. Grep for users of the `export_test.go` aliases, plus a read of `export_test.go`: its remaining lines were outside the diff hunk.
