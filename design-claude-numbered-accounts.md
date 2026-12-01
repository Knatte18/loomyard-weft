# Numbered Claude accounts, the most-quota-left pick, the account status line and the board entry's account field

`claude-numbered-accounts` · Task · feature, claude, board, config, profiles · running · Code-Burler-Review

Decision record: [Sketch](decision-claude-numbered-accounts.md)

Filed from the Sketch `board-entry-claude-account`.

### Numbered accounts, the pick and the status line (D4, D8, D13)

Takes: Today's account model in internal/shuttleengine/claudeengine: the accounts list and account_pins (accountconfig.go, config.go ConfigSpec and RetiredKeys), the account file's worktrees map (accountstore.go), the weighted pick (accountpick.go, accountkeeper.go PickAccount), SwitchAccount (accountswitch.go), the launch account (accountenv.go), the transcript search (transcriptread.go) and RecordStatusLine (accountverbs.go); creel-daemon-idle-cpu's change to claudeengine/sessionname_test.go.
Delivers: D4 whole but the row clause of its transcript search, which account-rows-at-launch moves onto D5's rows: account <n> is ~/.claude-account<n> derived from the number, default is ~/.claude with no CLAUDE_CONFIG_DIR; claude.registered_accounts, a machine-layer map from number to windows; the old accounts and account_pins join RetiredKeys as CategoryMachine and read as absent, with the once-per-process-per-file-and-key-set warning naming lym config claude --layer machine with one --unset per key the file holds (the added entry 'Old account keys read as absent with a warning'); names, config_dir, weights and the pick counters go; the transcript search covers ~/.claude, the listed numbers' directories, the worktree's recorded account and an account.json config_dir of a session launched before this change. D8 whole: the pick replaces today's weighted pick at today's pick sites (the keeper's PickAccount at worktree creation, the launch's pick and SwitchAccount's target), so until account-rows-at-launch lands every worktree picks and switches over the registered numbers as auto does, in today's worktrees map. D13 whole, with D7's last sentence and the added entry 'Every session shows the account line': every launched session gets the status line whatever its account, also in a hub that registers none, and lym claude statusline records readings for default and the listed numbers only; account-rows-at-launch carries the D7 criterion that pins it. lym claude account set takes a listed number in place of a name until account-rows-at-launch gives it D10's values. The added entry 'Accounts are registered per hub' gets its list here: auto picks among the hub's registered numbers, all of them.
Exports: claude.registered_accounts in the claude config spec, which D1's registration check below reads on the owner machine; a reader of the registered numbers with each number's directory and login check (darwin: the directory exists); the D8 pick over a candidate set with an excluded account, which account-rows-at-launch calls for auto rows and the switch.

### The board entry's account field (D1)

Takes: D4's claude.registered_accounts key above, read from the machine layer on the entry's owner machine; boardengine.Task and its profile handling (task.go checkProjectFields, store.go's upsert field list, replay.go's merge field table, runlock.go); boardcli's upsert and promote (cli.go), refuseRunSettingsCaller and prepareRunSettings' notice (runsettings.go); configreg.PrepareRunSettings; runprofile's profile decode; the beam flag in boardengine.SetOwners (ownerset.go).
Delivers: D1 whole: boardengine.Task gains account as text, empty meaning unset; a task, note and plain project carry it and a note keeps it on promotion; a beam project refuses it naming lym config beam --set account=<value>; the beam flag refuses a project holding account or run_settings with the way forward; a value is default, auto or a positive decimal integer, text or a JSON number, stored as text, anything else refused naming the three forms; on the owner machine upsert and promote --account refuse a number claude.registered_accounts does not list, naming a registered number, default, auto or lym config claude --layer machine, and a write from another machine leaves the check to D5; both verbs pass refuseRunSettingsCaller; no scope change under the run lock; the replay merge keeps it beside profile; a change at or past Worktree-Create returns the notice naming lym claude account set; run_settings and a run profile's settings refuse beam.account naming the account field. The added entry 'Accounts are registered per hub': the refusal at the board write.
Exports: Task.Account, which project-chain-settings reads as an entry's beam.account and renders in the board's account column.

The task changes these packages:

- internal/shuttleengine/claudeengine (about 1000 changed lines)
- internal/claudecli (about 60 changed lines)
- internal/boardengine (about 350 changed lines)
- internal/boardcli (about 450 changed lines)
- internal/configreg (about 60 changed lines)
- internal/runprofile (about 60 changed lines)
