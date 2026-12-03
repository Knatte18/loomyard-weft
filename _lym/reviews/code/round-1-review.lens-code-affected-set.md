```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens review is done: I found two LOW consistency findings, and every other member of the affected set is covered.

**Per change: what I found and whether it is covered**

1. **The `account set` routing, prime and beam now allowed** (`claudecli/cli.go`, `doc.go`, `placeaccount.go`).
   - The Long help, the package doc and `docs/reference/claude-accounts.md` are updated. Covered.
   - In `claudeengine/accountverbs.go:43,55`, `SetAccount` still refuses the prime and a beam, and the `claudeengine/doc.go:182` comment says so. Still true: the CLI now sends those worktrees to `setPlaceAccount` and never calls `SetAccount` for them. Covered.
   - `pattern/PATTERN-config-layers.md` (Per-task beam settings) says only `account set &lt;letter&gt;` in a task worktree writes a pin. Still true, since the prime and beam path writes no pin. Covered.
   - `boardcli/runsettings.go:117` is about a pair's entry account notice and is not affected. Covered.
   - Orch role text and stencils: no mention of `account set` or `/login` under `internal/contracts` or `heddleengine`. Covered.
   - Long help wording: it says the tasks' account "ran under", but the code writes the account the tasks *resolve to* now, read through `dobbyengine.LookupTaskAccount`. This is F2 below.

2. **`refuseRunSession` now lets orch strands through.**
   - `cli_test.go` was changed to match: the task-session row now uses role `darn`, and there are prime and beam orch rows. This is a licensed behaviour change, not a loosened check.
   - `claudecli/doc.go` and the refusal text agree with the new behaviour. Covered.

3. **`startOrch`: a live orch whose account fails the check is now relaunched** (`orchcli/start.go`).
   - `orchcli/doc.go` gains the "The orch's account" section, and `claude-accounts.md` gains its new section. Covered.
   - The doc comment on `startOrch` itself, at `start.go:657-661`, still says "A live strand with a live watcher is left alone, a live strand with a dead watcher gets a watcher". The diff makes both relaunch when the check fails. Not covered: F1.
   - The report's `actionRelaunched` was already a known action value (asserted in `start_test.go:495,794`), so no new output shape. Covered.

4. **`spawnWatcherProcess` refactored into `startDetached`, plus the hidden `move-account` verb and `StartAccountMove`.**
   - The `spawn.go` file header is updated.
   - The spawn is still logged and reaped with `cmd.Wait` in a goroutine, as PATTERN-child-processes asks, and the binary still comes from `selfexec.LymBinary`.
   - The verb is hidden with the internal audience, so it needs no user doc. `orchcli/doc.go` names it. Covered.

5. **`AccountKeeper.RenewLaunchedAccount`, `AccountRenewal`, `RunAccountRenewal` and `Runner.RenewAccount`.**
   - `claudeengine` implements the method, and the compile-time assertion in `claudeengine/accountkeeper.go:15` holds.
   - `claudeengine/doc.go` is updated. Covered.
   - No other `AccountKeeper` implementation turned up; a stand-in that fails to compile would be the gate's to report.

6. **`dobbyengine.OwnTaskAccount`, and the `beam.account` template comment.**
   - The template comment is updated. Per-task reads still go only through `dobbyengine`, as PATTERN-config-layers requires. Covered.

7. **`beamcli` `createDeps.ResolveAccount` and `resolveBeamAccount`.**
   - The `createDeps` doc, the `createSteps` doc and `beamcli/doc.go` are updated.
   - The test world fills the new field, and a failure row is added.
   - `docs/overview.md:532` ("only checks that its account setting resolves, and picks nothing") stays true. Covered.

8. **Declared PATTERN changes:** the directive declares none. **Commit trailers:** no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer in the range, and none is needed. Covered.

**Findings**

- **F1 · LOW · consistency · `internal/orchcli/start.go:657-661` (`startOrch` doc comment)**
  - The comment still says a live strand with a live watcher is left alone, and one with a dead watcher only gets a watcher.
  - The diff makes both branches call `renewOrchAccount` and relaunch with a resume when the account check fails.
  - Evidence: `start.go:695-728`, against the comment at `start.go:657-661`.

- **F2 · NIT · consistency · `internal/claudecli/cli.go` (`accountSetCmd` Long text)**
  - The help says the verb writes to `beam.task_account` "the account its tasks ran under".
  - The code writes the account the tasks resolve to before the change, from the setting lookup, not from any account a session ran under.
  - Evidence: `placeaccount.go` `tasksAccountToKeep`, and `docs/reference/claude-accounts.md:22` ("the account its tasks resolve to now").

**Tool calls**
1. Grepped docs, pattern, internal and specs for "account set" and the old refusal wording, to find stale mentions outside the diff.
2. Grepped the candidate files for "account set" lines, and searched for `move-account` and orch-action mentions in the docs, to judge whether each mention went stale.
3. Searched stencils and orch docs for account and `/login` claims and the bring-up action words, which were not in context.
4. Read the head of `orchcli/doc.go` and searched stencil directories, to check the package doc's verb list and bring-up wording.
5. Grepped the orch role text (`contracts/orchrole`) and `heddleengine` for account claims, to check that no instruction says `account set` refuses the prime.
6. Grepped `docs/overview.md` for account and relaunch claims, because the first search matched that file.

I created no throwaway repository.
