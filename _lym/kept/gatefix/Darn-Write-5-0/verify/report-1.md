The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/beamcli/deps.go:96: line length: // It drops any row an earlier worktree of the slug left, then refuses a setting that resolves to no account this machine can run on.
internal/claudecli/doc.go:12: wrapped break: // When that worktree's own files set no beam.task_account, it first writes there the account its tasks resolved to,
internal/claudecli/doc.go:16: line length: // It refuses a session whose strand name, read from agentname.StrandNameEnv, carries a task's slug with a role other than orch.
internal/claudecli/placeaccount.go:28: wrapped break: // When the worktree's own files set no beam.task_account, it writes there the account its tasks resolve to before the change,
internal/claudecli/placeaccount.go:28: line length: // When the worktree's own files set no beam.task_account, it writes there the account its tasks resolve to before the change,
internal/claudecli/placeaccount_integration_test.go:18: line length: // TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount pins that set in the prime changes the orch's account alone.
internal/claudecli/placeaccount_integration_test.go:20: line length: // A later set finds that task account and writes none, and a letter whose number the machine does not register is refused.
internal/claudecli/testmain_test.go:2: wrapped break: // so a hub fixture's git never reads the operator's global gitconfig,
internal/dobbyengine/tasksetting.go:194: line length: // set is false when neither its worktree file nor its local file sets a non-empty value, as the lookup reads an empty one.
internal/orchcli/accountrenew_test.go:1: line length: // accountrenew_test.go drives the bring-up's check of a live orch's account and the move-account relaunch over the start harness's fakes.
internal/orchcli/cli.go:154: line length: // renewAccount moves the account record of the run of the strand guid onto the account the orch's setting resolves to now.
internal/orchcli/doc.go:49: wrapped break: // The verb waits for the process that started it to exit, then relaunches the live orch under `start.lock`
internal/orchcli/moveaccount.go:35: line length: // StartAccountMove starts `<lym> orch move-account` detached in the worktree at location, its output appended to the orch's watch log.
internal/orchcli/moveaccount.go:36: wrapped break: // The child waits for the process afterPID to exit, then relaunches the orch with a resume
internal/orchcli/moveaccount.go:38: line length: // It returns once the child has started, and is a no-op under `go test`, since the running binary there is the test binary.
internal/orchcli/moveaccount.go:94: line length: // moveAccount relaunches the live orch strand with a resume on the account the orch's setting resolves to now, under start.lock.
internal/orchcli/spawn.go:2: line length: // the `lym orch watch` watcher that `start` launches, and the `lym orch move-account` relaunch an account change hands off.
internal/orchcli/spawn.go:33: line length: // startDetached starts `<lym> args...` detached in dir, with its output appended to the log at logPath, and returns its pid.
internal/orchcli/start.go:721: line length: // The live watcher follows the new strand, or exits had it read the old one gone; a second watcher exits when the first is live.
internal/shuttleengine/accountkeeper.go:47: line length: // RenewLaunchedAccount moves the record of the account the run in runDir launched under onto the account the told worktree's setting resolves to now.
internal/shuttleengine/accountkeeper.go:51: wrapped break: // under the value that lets the engine pick, the launched account must be one the hub's letters map to,
internal/shuttleengine/claudeengine/accountrenew.go:1: line length: // accountrenew.go implements shuttleengine.AccountKeeper's renewal of the account a run launched under for the Claude engine:
internal/shuttleengine/claudeengine/accountrenew.go:2: line length: // the check of that account against the told worktree's setting, and the move of the run's record onto the account resolved now.
internal/shuttleengine/claudeengine/accountrenew.go:57: line length: // launchedAccountRefusal returns why the account number a run launched under fails the told worktree's setting, empty when it passes.
internal/shuttleengine/claudeengine/accountrenew_test.go:1: line length: // accountrenew_test.go tests when the account a run launched under is moved onto the account its worktree's setting resolves to.
internal/shuttleengine/claudeengine/accountrenew_test.go:14: line length: // TestClaude_RenewLaunchedAccount pins which launched accounts fail the setting's check, and where the run's record moves.
internal/shuttleengine/session.go:263: line length: // With always unset it moves the run's record only when the launched account fails the check against the worktree's setting;
