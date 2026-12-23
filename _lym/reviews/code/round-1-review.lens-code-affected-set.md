```yaml
lens: code-affected-set
outcome: reported
```

**Task:** lens code-affected-set. I looked for what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **`WorktreeSeamRecorder.OnMadeDo` and its `onMade` field removed**
   - Its only caller was the deleted clone-failure step.
   - No mention is left in code, `pattern/` or the kit's `doc.go`. The recorder's type comment and package doc still hold.
   - `RequireCloneMadeWorktreeEvent` and `RequireWorktreeSeamWarning` each keep one caller, `cli_test.go:171-172`.
   - `RequireOneWorktreeEvent` has no caller, but it had none at the base either.
   - Covered.
2. **`SetPairPushForTest` returns nothing now**
   - Its one caller, `testmain_test.go:32`, ignores any result. Covered.
3. **`RunRecordPathsForTest`, `RunLocksForTest` and `RunHubPullForTest` removed**
   - No callers are left, and the header of `export_test.go` was rewritten to match.
   - The production functions behind them stay reachable through `InstallRequiredSeams` and the pull verb, so PATTERN-test-only-code holds. Covered.
4. **Subprocess entry point, `gitOutputCLI` and `writeFailingHook` removed from `cli_test.go`**
   - No users of the environment variable or the helpers are left.
   - `cmd/lym/cwdmutation_test.go:28,53` names `cli_test.go`, which still exists and still drives the verbs through `ExecuteIn`. Its reason and its empty allowlist stay true. Covered.
5. **`TestCommand_CloneFlow` trimmed**
   - The test comment, the file header and the `//testtiming:keep` line were all updated. Covered.
6. **Test files and top-level tests deleted or renamed**
   - Remaining mentions in `docs/research/**` are in report bodies and raw data. PATTERN-research-preamble says to leave those as they were.
   - `docs/benchmarks/test-redundancy.md:542` onward is a dated run with older `TestRunCLI_*` names, already stale before this diff.
   - Nothing in `PATTERN.md`, `pattern/`, `cmd/` or the guard lists names a deleted test or file. Covered.
7. **Research outcomes changed**
   - `no-fake-other-modules`, `test-cut-fault-study` and `test-git-call-sources` were each updated in both the preamble and the index entry, with the same content.
   - The claim that the webster state and the board and tapestry seeds are gone holds. A search of the package's tests for `SeedConfig`, `websterengine` and `state.json` finds nothing. Covered.
8. **Trace-sink ordering in the test package**
   - Readers are `anchor_integration_test.go:31,50`. No test takes the write side. Not covered; see finding 1.
9. **Rules, stencils and commit trailers**
   - The diff touches no stencil and declares no PATTERN change. I found no departure that would need a trailer. Covered.

**Findings**

1. **NIT, `consistency`, `internal/fabriccli/testmain_test.go:21`**
   - **Summary:** The comment on `traceSinkMu` says a test that asserts where the sink points holds the write side. No test in the package does.
   - **Evidence:** The only lock calls are the read locks at `anchor_integration_test.go:31-32` and `:50-51`. The one test that asserts the sink, the bypass-push step of `TestCommand_PushAndSyncFlow`, takes no lock. Its own comment (`addpushsync_integration_test.go:26-30`) says it relies on being serial.
   - **Effect:** No race follows, because the package's parallel tests are paused while a serial test runs. The mutex has only readers, so it orders nothing.
   - **Fix:** Remove the mutex and its read locks, or reword the comment to say that the asserting test is serial.
   - **Not checked:** I did not check whether the base had a writer, so this may predate the diff.

**Tool calls (6)**

1. The fabriccli section of `test-redundancy.md`, plus PATTERN-test-only-code and PATTERN-research-preamble. The manifest lists the two pattern files as unread.
2. The hunks of the kit, seam, `cli_test.go` and docs. I needed the exact removed names after the context was summarized.
3. Users of `fabrickit`, and mentions of every removed function. My context had only a partial search.
4. `cwdmutation_test.go`, `worktreeseam.go` and the kit's `doc.go` whole. My context had only search hits or the diff.
5. Mentions of the deleted files and the subprocess entry, plus the research outcomes in full. My context had only truncated lines.
6. Remaining callers of shared helpers at HEAD and at the base, and leftover seeds. My context had no such comparison.

I created no throwaway repository.
