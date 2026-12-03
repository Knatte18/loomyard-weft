```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour, name the test that pins it, and flag narrow or missing tests.

**Behaviours and the tests that pin them**

1. **Every settings document, in every run mode, holds exactly one `PreToolUse(Agent)` entry carrying the worktree deny.**
   Pinned by `TestBuildSettings_AgentWorktreeGuardAndForkGuard`, whose six mode rows each assert one Agent command holding `steerAgentWorktreeDeny` (`settings_test.go:632`).
   The settings golden and the count in `TestBuildSettings_DenyToggleMatrix` (11) also hold it.
2. **The hook denies a call setting `"isolation":"worktree"`, lets other calls through, and exits 0.**
   Pinned by `TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree` (`hookcmd_integration_test.go:507`).
   It runs the command `buildSettings` rendered under `sh`, so it would fail if no Agent entry were installed.
3. **The steer text holds no character that would break the echoed JSON.**
   Pinned by the package `init` panic over `standingDeniesFor` (`settings.go:654`), which covers the new deny.
4. **The `agent-worktree-deny` guard is keyed to the Claude engine, so the parity comparison skips it.**
   Pinned by `TestPrepare_WritesTheManifest`, whose expected item carries `Engine: engineName` (`manifest_test.go:140`).
   Dropping the key would also fail the parity tests (`TestSeats_CodexManifestHoldsClaudes`, `TestProducers_CodexManifestHoldsClaudes`), because Codex has no such guard and `MissingItems` compares only items with an empty Engine (`shuttleengine/manifest.go:156`).
5. **The orphan scan skips a worktree under `.claude/worktrees/`.**
   Pinned by `TestDobbyOrphans_ListsOnlyAPairNoBoardEntryAndNoRunDirectoryNames` (`leftoverpairs_integration_test.go:41,58`).
   I checked that this test would have failed before the fix:
   - `ResolveWorktree` on `<prime>/.claude/worktrees/agent-1` finds no recorded anchor and falls back to `.` (`lymcwd/anchor.go:182-197`).
   - `PairLastCommit` skips the absent records sibling and reads the code tip (`fabricengine/orphan.go:19-21`).
   - So before the fix, `agent-1` would have been listed and `len(got) != 1` would fail.
6. **Real lym pairs are still scanned.** Pinned by the same test, which still wants the `orphan` pair.
7. **The skip matches on path segments, not a substring.** No test covers this. It is a single branch case, so under the lens it is no finding.

**Findings**

- **LOW** | class `design` | `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:507`
  `TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree` is a narrow test that the existing broad `TestShellGuardDenies_RenderedCommandsGrepThePayload` (`hookcmd_integration_test.go:463`) could hold.
  Both run a rendered `PreToolUse` deny command under `sh` against a JSON payload. Both assert the same pair: the `denyJSON(steer)+"\n"` output on a match, or nothing, with exit 0.
  Evidence: `hookcmd_integration_test.go:463-503` and `507-546`.
  Fix: make the broad test's rows name a deny from `standingDeniesFor`, plus a tool name and a tool input. The three Agent cases then become rows of that test, and the separate test is dropped.

**Tool calls**

- Read `resolveCore`, `anchorRelOrRoot` and the orphan test body. My context lacked them, and I needed them to tell whether the new orphan-test row fails without the fix.
- Read `PairLastCommit` and `readRecordedAnchor`. My context lacked them, and I needed them to confirm that the pre-fix scan would list `agent-1` rather than warn and drop it.

I created no throwaway repository.
