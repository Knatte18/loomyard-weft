# A machine-wide Claude account registry, lym claude login and run, and one desktop launcher per registered account

`account-registry` · Task · feature, claude, cwd, shuttle, desktop · running · Code-Burler-Review

Decision record: [Sketch](decision-account-registry.md)

Filed from the Sketch `claude-accounts-design`.

Takes: today's per-hub claude.registered_accounts and the retired accounts list, internal/state, internal/lock and internal/fslink, and the hand-opened launch in claudeengine's command.go
Delivers: D2 whole: the registry record in its own directory under the per-user lym state directory, named by lymdirs; its one-time seed from the ~/.claude-account<n> directories; lym claude account register <n>, creating a missing directory and linking only absent shared entries, and unregister; claude.registered_accounts with its thresholds joins the retired account keys, the retired accounts migration writes the registry, a default row or record reads as none; the threshold check of today's auto pick goes, since its thresholds retire (D9's removal of the threshold check). D4 for a number: lym claude login <n> and lym claude run <n> in the operator's terminal, the chooser over the registered numbers and its non-terminal refusal, the child logged and waited on; account-letters adds the letter form. D5 whole: lym-account-<n> launchers beside the hub launchers, added by register and removed by unregister, kept equal to the registry by lym machine start, whose gone-hub removal matches only hub launchers
Exports: the account capability's registry methods on shuttleengine.AccountKeeper: register, unregister, and the registered numbers each with its directory and whether it holds a login; the operator launch, which account-usage-ledger gives its status line with kind operator

The part changes these packages:

- internal/shuttleengine/claudeengine (about 850 changed lines)
- internal/claudecli (about 400 changed lines)
- internal/lymdirs (about 30 changed lines)
- internal/shuttleengine (about 100 changed lines)
- internal/shuttleengines (about 20 changed lines)
- internal/desktoplauncher (about 220 changed lines)
- internal/machinecli (about 100 changed lines)
