```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced the diff's changes to the decisions the amended board entry delivers (D3, D6, D11) and to its two `Added after Discussion` entries.

**Decisions and the changes that build them**

- **Goal / D3, the counter becomes a declared concern.** Built by:
  - `internal/langtable/counters.go` and `doc.go`, which declare the kinds, results formats, test cache and placement facts;
  - `internal/gateslot/tiers.go` `checkTierCounter`, with `doc.go` and `template.yaml`;
  - `internal/gatecli/counterkinds.go`, the `counterKinds` registry that holds `newCounter`, `resultsArgsRefusal`, the owned-words functions and `resultsFileLines`;
  - `junitcounter.go` replacing `pytestcounter.go`;
  - `invocationresults.go`, `farmattempt.go`, `tierrun.go` (`noTestNotice`, `resultsFileLines`), `trx.go` (old switch removed), `redfirstpython.go` and `tiers.go` (`vetStepRun`);
  - `farmroute.go` setting `RunFacts` from the declaration, and `farmcore/placement.go`;
  - `farmwire/runmessages.go` (`ResultsFormat`, `AsksForJUnitFile`) and `messages.go` (`ProtocolVersion` 11→12);
  - `farmserve` `runner.go` and `runsession.go`;
  - `PATTERN-language-table.md`, which adds the counter registry. The record's constraint "D3 adds the counter concern under the same rule" licenses this.
- **Goal / D11, the vitest counter.** Built by:
  - the `CounterVitest` declaration and the `vitestRunner` entry;
  - `vitestResultsWords`, `vitestOwnedResultsWord` and `vitestPassWithNoTests`;
  - the `invocation.share` flag in `tiers.go` `scopeInvocations`, with share words on the local path (`startInvocationResults`) and the farm path (`farmRunRequest`);
  - `testdata/junit` vitest recordings and their `sources.txt` lines;
  - the `junit.go` doc line;
  - the `countersdoc.go` vitest paragraph.
- **Goal / D6, farm dependency directories belong to their kind.** Built by:
  - `lymdirs` `FarmDependencyRootName`, `FarmFetchRootName` and `FarmRetiredFetchRootName`;
  - `farmserve/python.go`: `uvLockDirName`, `settings` setting `UV_FIND_LINKS`, and the `ownSharedParts` move;
  - `trim.go` `itemHeldParts`;
  - the `UV_FIND_LINKS` line removed from `languages.yaml`;
  - `farmlisten` `DependencySource.FetchRoot` and the `uvlock.go` wheel root;
  - gatecli `farmFetchRoot` and the retired-root removal in `worktreeTree.Dependencies`;
  - the `ramroot.go` sweep, which removes `pythonwheels` because no kind names it;
  - `docs/gate-farm.md`, `docs/languages.md`, `docs/python-hub.md`, and the `farmdoc.go` and `farmserve/doc.go` lines.
- **Added entry (parent), "Unobserved npm and vitest facts stay unpinned".** No code is asked for. Fact 4 (the vitest load-error record) is pinned by `vitest-load-error.xml` and its `TestRunTierReadsTheJUnitFile` row. The other facts belong to D13 and D14, outside this part.
- **Added entry (arbiter), "F1: the four npm and vitest facts stay unpinned until the D11, D13 and D14 tests run".** Same trace: the D11 recording pins fact 4, and facts 1–3 belong to later parts.

**Changes that trace to no decision directly, and what forces them**

- `gatecli/doc.go` → `countersdoc.go`: the Counters section moves out because D3/D11 grow it, and `PATTERN-file-length` caps `doc.go`. Forced.
- `ramroot.go`, `sharedDirNames` (top directory of a nested name) and `linkSharedCaches` (creates the link's parent): D6's nested `deps/uv-lock` name forces both.
- `farmresults.go` temp prefix `gate-pytest-` → `gate-junit-`, and the matching prefix in `invocationresults.go`: forced by the shared JUnit counter (D3/D11).
- `junit_integration_test.go`, where the recorder keeps other runners' `sources.txt` lines: forced by the D11 vitest lines in the shared `sources.txt`.
- Test edits in `counters_test.go`, `farmroute_test.go`, `green_test.go`, `tiers_test.go`, `trx_test.go`, `tierrun_spawn_test.go`, `redfirstpython_integration_test.go`, the `farmserve` tests, the `farmlisten` socket test and `pairing_test.go`: forced by the removed `gateslot` constants and the renamed wire field and directories.
- Commit dc9c0ced (the Python farm test reads the RAM root through `/proc/&lt;pid&gt;/root`): a fix to D6's own acceptance test. Forced.

**Findings**

None. Every change traces to D3, D6 or D11, or is an edit one of them forces. Each decision and added entry is built in what this part covers. D6's pointer to D14's run-preparation method and the D13/D14 facts belong to later parts, as the record says.

Tool calls: none. I created no throwaway repositories.
