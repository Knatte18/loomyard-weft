```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I name the test that would fail if it broke.

**Critical behaviours and the test that pins each**

- **Two hubs merge into one machine-wide record:** `machineusage_test.go:245` `TwoHubsStatusLinesForOneAccountMergeIntoOneRecord`. Pinned.
- **A usage-limit block in one hub keeps another hub's pick off the account:** `machineusage_test.go:267`. Pinned.
- **A per-hub block still ahead reads as a block:** `machineusage_test.go:283`. Pinned only through the `hubAccountDirs` seam; see F1.
- **The one-time take of the newest per-hub reading, then the per-hub readings left unread:** `machineusage_test.go:306`. Pinned only through the seam; see F1.
- **The production lookup of hub directories:** `recordedHubAccountDirs`, which goes from `hubregistry.Open`/`Live` to `fabriclayout.ClaudeAccountsDir`. No test reaches it, because every test either sets the seam or reads an empty temporary state directory (grep of `claudeengine/*_test.go` for `hubregistry|hubforge` found nothing). None; see F1.
- **Ledger stamp and sampling on a change or after the spacing:** `sessionledger_test.go:633`. Pinned.
- **No `--launch` records the reading alone; `default` records nothing and succeeds; a call outside any hub stamps no hub:** `sessionledger_test.go:677`, `:693` and `:710`. Pinned; see F4 for the overlap.
- **Active launches from the stamp or a subagent transcript:** `sessionledger_test.go:731`. Pinned.
- **Pruning at 24 hours:** `sessionledger_test.go:755`. Pinned.
- **The stored block and the take mark survive a status line write (`mergeUsage` keeps every other field):** the block is pinned by `accountverbs_test.go` row `TheStoredBlockedUntilSurvivesAWrite`. No test pins `HubReadingTaken` surviving a merge, but it is not critical: the take only happens on a record with no windows.
- **A run's status line command, with kind, model, launch, activity and `refreshInterval` 60:** `accountenv_test.go:59-62` (`TestPrepare_ExportsTheResolvedAccount`), as an exact string. Pinned.
- **An opened session's status line command:** `command_test.go:752-755` checks only a prefix and a suffix. Loosened; see F2.
- **The operator's `lym claude login`/`run` sessions get the `operator` status line (`OperatorLaunch`, `operatorStatusLineArgs`, `operatorModel`):** None. A grep of every `_test.go` under `internal` for `OperatorLaunch|operatorModel|sessionKind|statusLineCommand` found nothing. See F3.

**Findings**

- **F1 — BLOCKING, design.**
  - Location: `internal/shuttleengine/claudeengine/claudeengine.go` (the `hubAccountDirs` seam) and `machineusage_test.go:289` and `:311`.
  - Summary: the tests fill `hubAccountDirs` with a hand-written list of directories, standing in for the hub record of `internal/hubregistry`. That is another module's state, which PATTERN-test-stand-ins forbids: "a function in a seam field" is a stand-in, and production fills this seam from `hubregistry`. So the real path, `recordedHubAccountDirs` → `hubregistry.Live` → `fabriclayout.ClaudeAccountsDir`, is never driven. A wrong hub path would silently drop both the take and the per-hub blocks at the upgrade, and the "the hub record names" half of acceptance criterion D6 would go untested.
  - Evidence: `pattern/PATTERN-test-stand-ins.md` ("A repository module has no stand-in"; "An interface the module under test declares does not make its fake the module's own"); `machineusage_test.go:289` and `:311`; `machineusage.go:156-191`.
  - Fix: register the hubs through `hubforge` or `hubregistry`'s own writer, then drive `accountUsage` over the real record.
- **F2 — MEDIUM, design. Loosened check with no `Loosened-Check:` trailer.**
  - Location: `internal/shuttleengine/claudeengine/command_test.go:752-755` (`checkOpenCreelFiles`).
  - Summary: the status line assertion was exact equality at the review base and is now `HasPrefix(wantStatusLine+" --kind ")` plus `HasSuffix(" --launch '<id>'")`. It now admits any kind and any model, and the change drops the exact check on the base command. No commit in the range carries a `Loosened-Check:` trailer.
  - Evidence: the base version at `31f5bee88:command_test.go` around line 757 was `statusLine.Command != wantStatusLine`; `git log` of the range shows no trailer.
- **F3 — MEDIUM, design. A behaviour the diff adds has no test.**
  - Location: `internal/shuttleengine/claudeengine/statusline.go:80-113` and `accountregistry.go:311-318`.
  - Summary: no test covers `OperatorLaunch` prepending `--settings` with the `operator` status line, nor `operatorModel`'s parsing of `--model`/`--model=`. If it broke, the operator's sessions would silently record no usage or ledger entries. The usage record feeds every account pick.
  - Evidence: a grep of `_test.go` files for these symbols found none.
- **F4 — LOW, consistency. Narrow tests that an existing broad test could hold.**
  - Location: `sessionledger_test.go:677` (`ACallWithoutALaunchRecordsTheReadingAlone`) and `:693` (`ADefaultCallRecordsNothingAndSucceeds`).
  - Summary: `TestClaude_RecordStatusLine` in `accountverbs_test.go` already holds both cases: it calls without a launch on numbered accounts and checks the merged windows, and its row `TheDefaultAccountShowsItsWindowAndWritesNoRecord` covers `default`. The new subtests add only a check that no ledger or sample log exists. That check could be a `launch` field plus a "no ledger" assertion in that table.
  - Evidence: rows of `accountverbs_test.go` (lines 61-90 of the file).
- **F5 — LOW, design. Loosened check with no `Loosened-Check:` trailer.**
  - Location: `internal/shuttleengine/claudeengine/accountmigrate_test.go:127-128`.
  - Summary: `reflect.DeepEqual(seeded, usageRecord{})` became a check of windows and block alone, so the test now accepts any other field. That is presumably to admit `HubReadingTaken`. No trailer names the loosening or its cause.
  - Evidence: the diff hunk at `accountmigrate_test.go:125-128`.

**Tool calls**

1. A grep of `accountstore_test.go`, of every test file for the operator and status line symbols, of the base `command_test.go` assertion, and of `claudeengine` tests for `hubregistry`/`hubforge`. My context lacked the test-side coverage and the exact assertion at the review base.
2. The row names of `TestClaude_RecordStatusLine` in `accountverbs_test.go`. My context had only its diff hunk, not its rows, which I needed to judge the overlap.

No throwaway repositories were created.
