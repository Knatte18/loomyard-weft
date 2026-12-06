```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of this diff (code-tests lens).

**Critical behaviours and the test that pins each**
- **`lym s` from a host shell over an area hub runs and is not refused; it runs only `beam start` and `reed attach`.** This is the bug being fixed. Partly pinned: `cmd/lym/shortcuts_test.go` `TestShortcuts_FileAndRootListing` checks what `exemptOverAreaHub` and `argvExemptOverAreaHub` answer for the shipped shortcuts, and the new row in `internal/shortcutcli/shortcut_test.go` `TestShortcut_Run` checks that a filtered argv does not run. No test covers the link between them: `shortcutRunsArgv` reading `underAreaHub`, and the shortcut's pre-run passing the area check. `TestAreaHubRefusal` only changes the expected way-forward text. **None end to end.**
- **Write on the Claude account directory, which is created when absent.** Pinned by `TestRuleset` in `internal/areaengine/ruleset_test.go` (rule and contract) and by `TestArea/APaneTakesAClaudeAccountAndReachesSSHWithoutAKey` in `internal/areacli/area_test.go:1463`. That subtest probes write on `ledger.json.lock` and `registry.json.lock`.
- **The area can read `~/.ssh/known_hosts` but no private key.** Pinned by the same `TestArea` subtest (it reads `known_hosts`, and reading `id_ed25519` is refused) and by `TestRuleset`.
- **The area can connect to the agent socket that `SSH_AUTH_SOCK` names, and its environment carries only that socket.** Pinned by the `TestArea` subtest's connect probe and by `TestEnv/AreaEnvTakesTheAgentSocketFromTheRootsAlone`.
- **No agent is passed in when `SSH_AUTH_SOCK` names no socket.** Pinned by the existing `TestArea` check of `secretNames` (`area_test.go:410`, `:588`, `:672`), where the flow's `SSH_AUTH_SOCK=/secret` names no socket.
- **An empty geometry gives no known-hosts or agent rule.** Pinned by `TestRuleset`'s empty-geometry case.
- **`CheckWrites` lets the Claude account directory sit under a host input.** Pinned by `TestCheckWrites/OwnCreelAndClaudeAccountDirectoriesUnderHostInputsPass`.

**Findings**

1. MEDIUM · design · `cmd/lym/main.go:73` (`shortcutRunsArgv`) and `cmd/lym/shortcuts_test.go:114-129`
   - Summary: no test runs `lym s` over an area hub from a host shell. If the `underAreaHub` wiring or the pre-run exemption broke, `lym s` would be refused again or would run its adopt, and no test would fail.
   - Evidence: `cmd/lym/areahubrefusal_integration_test.go:73` only changes the way-forward constant, and a grep finds no `lym s` run in that file. `shortcuts_test.go` calls the predicates directly and never runs the shortcut command.
   - Fix: add a `lym s` row to `TestAreaHubRefusal`, or to `TestArea`'s host-shell beam-start subtest (`area_test.go:1436`). It should assert that `lym s` is not refused and that `beam start` runs inside the area.

2. LOW · consistency · `internal/areaengine/env_test.go:92-105`
   - Summary: the new subtest `AreaEnvTakesTheAgentSocketFromTheRootsAlone` is narrow. One broad test already holds this case: `AreaEnvKeepsTheAllowListAndSetsTheRoots` (`env_test.go:34-46`) compares the whole environment with `cmp.Diff`, and its host input already holds `SSH_AUTH_SOCK=/run/ssh`.
   - Fix: set `SSHAgentSocket` in that subtest's roots, add `SSH_AUTH_SOCK=/run/user/1000/gcr/ssh` to its `want`, and drop the new subtest.

Tool calls:
- Grepped `cmd/lym/areahubrefusal_integration_test.go` for a `lym s` run and `env_test.go`'s host list, because the manifest held neither.
- Read `internal/areaengine/env_test.go:14-46` to see the existing broad `TestEnv` subtest, which the manifest did not cover.

No throwaway repository was created.
