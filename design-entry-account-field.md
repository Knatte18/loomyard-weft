# The board entry's account field: values, upsert and promote, the owner-machine registration check and its refusals

`entry-account-field` · Task · feature, board, config, profiles · draft

Decision record: [Sketch](decision-entry-account-field.md)

Depends on: [`claude-numbered-accounts`](design-claude-numbered-accounts.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: claude-numbered-accounts' claude.registered_accounts key, read from the machine layer on the entry's owner machine; boardengine.Task and its profile handling (task.go checkProjectFields, store.go's upsert field list, replay.go's merge field table, runlock.go); boardcli's upsert and promote (cli.go), refuseRunSettingsCaller and prepareRunSettings' notice (runsettings.go); configreg.PrepareRunSettings; runprofile's profile decode; the beam flag in boardengine.SetOwners (ownerset.go).
Delivers: D1 whole: boardengine.Task gains account as text, empty meaning unset; a task, note and plain project carry it and a note keeps it on promotion; a beam project refuses it naming lym config beam --set account=<value>; the beam flag refuses a project holding account or run_settings with the way forward; a value is default, auto or a positive decimal integer, text or a JSON number, stored as text, anything else refused naming the three forms; on the owner machine upsert and promote --account refuse a number claude.registered_accounts does not list, naming a registered number, default, auto or lym config claude --layer machine, and a write from another machine leaves the check to D5; both verbs pass refuseRunSettingsCaller; no scope change under the run lock; the replay merge keeps it beside profile; a change at or past Worktree-Create returns the notice naming lym claude account set; run_settings and a run profile's settings refuse beam.account naming the account field. The added entry 'Accounts are registered per hub': the refusal at the board write.
Exports: Task.Account, which project-chain-settings reads as an entry's beam.account and account-board-column-docs renders.

The part changes these packages:

- internal/boardengine (about 350 changed lines)
- internal/boardcli (about 450 changed lines)
- internal/configreg (about 60 changed lines)
- internal/runprofile (about 60 changed lines)
