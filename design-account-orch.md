# An orch found alive runs on a usable account of its setting, and lym claude account set moves a running orch

`account-orch` · Task · feature, orch, claude, shuttle · draft

Decision record: [Sketch](decision-account-orch.md)

Depends on: [`account-pick-admission`](design-account-pick-admission.md), [`config-version-skew`](design-config-version-skew.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-pick-admission's relaunch on a freshly resolved account, account-task-account's lookup and task_account, and the launched-account record
Delivers: D12 whole: beam-up checks an alive orch's launched account against its setting and relaunches it with a resume when the check fails; lym beam create resolves the account before the first orch launch. D13's prime and beam steps: lym claude account set <letter|auto> in the prime or a beam writes beam.account through the config verb, first writing the tasks' resolved account into an unset task_account, and hands the orch's relaunch to a detached child started as orchcli starts its watcher
Exports: nothing new

The part changes these packages:

- internal/orchcli (about 550 changed lines)
- internal/claudecli (about 200 changed lines)
- internal/shuttleengine/claudeengine (about 150 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/beamcli (about 40 changed lines)
