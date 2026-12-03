```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points and the `Added after Discussion` entries of the decision record (there is no plan).

**Decisions**

The decision record alone is the answer key, so the decisions are the goal points under `## Goal` plus the record's added entries:

- **G1.** D12 whole: beam-up checks an alive orch's launched account against its setting, and relaunches it with a resume when the check fails.
- **G2.** D12: `lym beam create` resolves the account before the first orch launch.
- **G3.** D13, prime and beam steps:
  - `lym claude account set &lt;letter|auto&gt;` writes `beam.account` through the config verb.
  - It first writes the tasks' resolved account into an unset `task_account`.
  - It hands the orch's relaunch to a detached child, started the way orchcli starts its watcher.
- **A1.** Added entry (parent): "Lettered accounts wait for config-version-skew".
- **A2.** Added entry (arbiter): "F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes".

**Changes, and the decision each traces to**

- **C1** traces to G1. Files: `shuttleengine/accountkeeper.go` (`RenewLaunchedAccount`, `AccountRenewal`, `RunAccountRenewal`), `shuttleengine/session.go` (`Runner.RenewAccount`), `claudeengine/accountrenew.go`, and `claudeengine/doc.go`.
- **C2** traces to G1. Files: `orchcli/start.go`, where `startOrch`'s spawn-watcher and already-running branches call `renewOrchAccount`, and `orchcli/cli.go`, which adds the `renewAccount` field and its wiring. The orchcli doc section is forced by C2.
- **C3** traces to G3, the detached child. Files: `orchcli/moveaccount.go` (`StartAccountMove`, the hidden `move-account` verb, `awaitExit`, `moveAccount`) and `orchcli/spawn.go`. The `startDetached` extraction is forced by G3's "started as orchcli starts its watcher". The `cli.go` registration of `moveAccountCmd` is also G3.
- **C4** traces to G3. Files: `claudecli/placeaccount.go` (`setPlaceAccount`, `tasksAccountToKeep`) and `claudecli/cli.go` (the `locationHere` split, the prime/beam branch in `RunE`, the Long and Short help). `claudecli/doc.go` is forced by C4.
- **C5** traces to G3. `claudecli/cli.go` `refuseRunSession` now passes strands of role orch. This is forced: D13's "the calling session … is the orch itself", and a beam orch's strand name carries the beam's slug.
- **C6** traces to G3 and the record's constraint that `beam.task_account` is read only through dobbyengine: `dobbyengine.OwnTaskAccount`.
- **C7** traces to G2. Files: `beamcli/create.go` (the `ResolveAccount` dep and its call before `StartRun`), `beamcli/deps.go` (`resolveBeamAccount`), and `beamcli/doc.go`.
- **C8** is forced by C4, since its stated behaviour goes stale: the `account` comment in `dobbyengine/template.yaml`.
- **C9** is forced by C1 through C7: `docs/reference/claude-accounts.md`.
- **C10** is forced: the tests. Files: `orchcli/accountrenew_test.go`, `claudeengine/accountrenew_test.go`, `claudecli/placeaccount_integration_test.go`, the `claudecli/cli_test.go` updates, and the `create_test.go` rows. `claudecli/testmain_test.go` adds `HermeticGitEnv`, which the new hub-fixture test needs.

**Each decision, and the changes that build it**

- **G1** is built by C1, C2, C9 and C10.
- **G2** is built by C7, C9 and C10.
- **G3** is built by C3, C4, C5, C6, C8, C9 and C10.
- **A1** and **A2** order board tasks and edit the record. No diff change can build them, and none is needed. The ordering on config-version-skew is the parent's to enforce, not the diff's.

No change is untraced, and no decision is left unbuilt.

**Findings**

- **F-scope-1**
  - Severity: LOW
  - Class: scope
  - Location: `internal/claudecli/cli.go#refuseRunSession`
  - Summary: the refusal now passes any orch-role strand in every worktree kind, task worktrees included. D13 needs a beam orch to pass only in the prime or a beam. A beam's orch can now pin or unpin a task's account, which D13 does not license.
  - Evidence: diff `003-internal-claudecli.diff` lines 49–56. The refusal runs before the kind branch at lines 102–114.
  - Fix: apply the orch-role pass only when the worktree kind is the prime or a beam. In a task worktree, keep refusing a strand that carries a slug, unless its slug is empty.

No tool calls made; no throwaway repositories created.
