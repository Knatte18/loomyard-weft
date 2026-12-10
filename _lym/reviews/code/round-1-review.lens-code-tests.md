```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

- **A non-orch session's scope writes `includeGitInstructions: false` and `permissions.deny` with one `Agent(<type>)` per `AgentsOff` entry.** Pinned by `TestSessionScope_WrittenSettingsPerRole`, rows OpenedSessionWithoutSkills, BoardSession and DarnWriter (`scope_test.go:96-112`). Each asserts the full key map through `buildSettings`, which is the document Prepare writes.
- **The orch session gets neither key.** Pinned by the same test's Orch row (`scope_test.go:89-95`). Its want string carries neither key, and `scopeSettingsKeys` now lists both (`scope_test.go:19`), so a leak into the orch fails the DeepEqual.
- **A scope that is switched off writes neither key.** Pinned by the ScopeOff row (`scope_test.go:120-123`, want `{}`).
- **An empty `agents_off` writes no `permissions` object, so no empty deny array.** Pinned by the WriterWithNoAgentTypeOff row (`scope_test.go:114-118`).
- **The shipped template's list reaches an opened session's written settings, and the orch's settings carry none.** Pinned by `TestSessionScope_ReachesWrittenSettings`, rows OpenLaunch and OpenLaunchOrch (`scope_test.go:267-303`). Both expected values are literals, so neither is tautological. For the orch, nil DeepEqual nil holds. Swapping the old "no permissions" assertion for this one tightened the check rather than loosening it.
- **The template parses into `AgentsOff`.** Pinned by `TestLoadConfig` (`config_test.go:80`).
- **The Prepare path writes the new keys into a run's settings.** No direct assertion in the Prepare subtest (`scope_test.go:220-237`). It is covered in effect: Prepare and OpenLaunch take the scope from the same `sessionScopeFor`, and the per-role table drives `buildSettings` itself. No finding.
- **The `--settings` deny list joins the worktree's `settings.local.json` deny list instead of replacing it.** No test, and none is reachable in the repository. This is Claude Code's merge semantics at an external boundary. No finding.

**Narrow tests:** the diff adds no new test function. WriterWithNoAgentTypeOff is a row in the existing broad table, not a separate test, so it raises no economy finding.

**Findings**

1. **LOW, consistency, `internal/shuttleengine/claudeengine/settings_test.go:44-54` (`TestBuildSettings_LeavesWorktreeSettingsOut`).** The test no longer checks what its doc comment says. The comment says "a session's document holds none of the worktree-wide keys", and `worktreeKeys` includes `"permissions"`. Since this diff, every non-orch session with the scope on carries a `permissions` object in its own document (`scope.go:131-137`; `scope_test.go` DarnWriter row). The test still passes only because it calls `buildSettings` with an empty `sessionScope{}` (`settings_test.go:71`). Its stated rule is now false for real runs, and it would hide a worktree-wide `permissions` entry leaking into the session document under an enabled scope. Fix: drop `"permissions"` from `worktreeKeys` and state in the doc comment that the session scope adds its own `permissions.deny`, or narrow the comment to say the hook-and-deny part of the document holds no worktree-wide key.

Tool calls:
- `sed` of `scope_test.go` lines 84-96, 120-140 and 215-262: the Orch and ScopeOff rows and the Prepare subtests are outside the diff hunks, so my context did not have them.
