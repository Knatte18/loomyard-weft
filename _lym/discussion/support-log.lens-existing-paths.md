```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code paths that read the test files, names, server keys and seams the record changes. There are 3 findings: 1 BLOCKING, 1 MEDIUM and 1 LOW.

**Findings**

1. **BLOCKING — D4 conflicts with D6 flow 1 (debug-log prune). A key registered before boot misreads reed's own server start.**
   - D4 gives every reedcli tier2 flow one hub-and-server start that calls `tmuxkit.KillOnCleanup` "before the first reed boot". D6's CLI lifecycle flow folds in `TestSmokeDebugLog`.
   - That test asserts the verbose `tmux-server-`, `tmux-client-` and `tmux-out-` logs that only reed's own server spawn writes. A kit pre-started server never writes them (PATTERN-test-isolation, "Hermetic servers").
   - Evidence: `internal/reedcli/smoke_debuglog_test.go` lines 61–64 register after `lym reed up`, with the comment "Registered after the boot on purpose, because the test asserts the verbose logs reed's own server spawn writes. A pre-started server never writes them."
   - Under D4's shared start, the debug-log subtest either fails or silently stops proving the prune and log write.
   - The same rule covers any subtest that pins reed's own server start, teardown or recovery. The record names none of them as exceptions, and is silent about which flows or subtests must register after boot.
   - Fix: D4 should state that a flow or subtest asserting on reed's own server start or its logs registers its key after reed's first boot. The debug-log case then either needs its own start inside flow 1 or stays outside the shared start.

2. **MEDIUM — D4 and D6's tier1 window flow: the reedcli rig's shared start includes a tmux registration.**
   - D4 adds the hub-and-server start (`hubforge.CopyHub`, then `tmuxkit.KillOnCleanup`) to "the one rig" of reedcli, and says every tier2 flow takes it.
   - D6's tier1 window flow also needs a `hubforge` hub from the same rig.
   - PATTERN-test-isolation says the registration "never sits in a helper a `tier1` test calls, since that would start a server in tier 1". Separately, `cmd/lym/tierpurity_test.go` fails a tier1 file that references a tmux spawn.
   - The record does not say the tier1 flow uses a hub start without the tmux registration. A plan that reuses the shared start for the tier1 flow would start a server in tier1, and `testmain.Main`'s socket check would fail the package.
   - Fix: D4 should keep the hub start and the tmux registration as separate helpers, with only tier2 flows taking the registration.

3. **LOW — D7: the `//testtiming:keep` markers and `docs/benchmarks/test-redundancy.md` read the tests D7 deletes.**
   - About 25 reed tests carry `//testtiming:keep` reasons. Each says what the test pins that its covering tests "run without asserting", for example the exact kill-session argv, the first-writer-wins binding repair, the dash-escape rule and the new-pane guard.
   - D7 deletes a test once a row or flow "covers its behaviour", but does not say that a kept test's stated pin must land as an assertion in that row or flow.
   - The redundancy report's "Kept" list names these tests, so it goes stale with nothing to refresh it.
   - The acceptance criterion "every rule a deleted test proved has a table row or a kept flow subtest" partly bounds this.
   - Fix: D7 should say that a test with a keep marker is deleted only when its replacement asserts what the marker's reason names. It should also say whether the redundancy report is regenerated with `-pkg` or left as a dated record.

**Paths traced**

- D2 and D3 (extracted pure functions):
  - **Survives:** the callers of `reviveDueLocked`, `classifyRecordedSessionLocked` and `strandNameLocked` keep their reads under the op lock. Only the decision moves.
  - **Survives:** `cmd/lym/filelength_test.go` ratchets `lifecycle.go` at 1063 lines, which the Constraints already cover.
  - **Survives:** `cmd/lym/daemonwakeups_test.go` lists `watchloop.go`, `namerepair.go`, `watchdog.go` and `barpush.go`. Extraction leaves those files in place.
- D4 (rigs):
  - **Breaks:** the debug-log key registration order (finding 1).
  - **Breaks:** a tier1 helper registering tmux (finding 2).
  - **Survives:** `realtmux_helper_test.go` already uses `tmuxkit.PackageServer`, and the ptykit harness moves in as a support file.
- D5 (contract tests kept):
  - **Survives:** the `internal/reedengine/doc.go` citations.
  - **Partly breaks:** `smoke_lifecycle_windows_test.go`'s comment names `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds` in `contract_integration_test.go`, which D5 may fold. D7 deletes that Windows test, so the comment goes with it.
- D6 and D7 (file deletions and renames):
  - **Survives, but only if the plan edits the entries:** `cmd/lym/tiersleep_test.go` (barpush) and `cmd/lym/cwdmutation_test.go` (both its allowlist entry and its watch line). The Constraints name both.
  - **Survives:** `cmd/lym/removestrand_test.go` and `configstrictness_test.go` are keyed by directory or package.
  - **Prose only:** `internal/webstercli/cli_tmux_test.go`'s comment cites `internal/reedcli/cli_integration_test.go` as its model shape. It goes stale if that file is folded or renamed, and the record does not mention it.
  - **Survives:** the files under `docs/research/*` are dated reports.
- D7 (keep markers): **partly breaks** (finding 3).
- D8 (figures): **survives**. `lym gate report` `package_costs` is read after whole-package runs.

**Tool calls**

1. I grepped for citations of reed test file paths outside reed, because my context did not list the docs and guards that cite them.
2. I counted the citing files from that saved output, because it was too large to read whole.
3. I grepped for guard allowlists keyed on reed paths and counted `testtiming:keep` markers. My context had only the two guard entries the writer found.
4. I grepped the tmux key registrations in reedcli tests and the reedengine rig, to check registration order against D4.
5. I read the registration spans in the debug-log, teardown and reap tests, to confirm the after-boot registration and its reason.
6. I read the keep-marker reasons in reed tests, to see what D7's deletions would drop.
