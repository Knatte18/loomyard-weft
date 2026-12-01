---
round: 1
focus:
  - "claudeengine/accountpick.go: does the pick judge every window an account reports, treat an unread account as 0, break ties to the lower number, and fall back to the earliest block end at worktree creation, a launch and `set auto`, while only the D9 switch leaves the worktree waiting?"
  - "claudeengine/accountconfig.go and config.go: do the retired `accounts` and `account_pins` read as absent with a once-per-process-per-file-and-key-set warning that names `--unset` only for keys the file holds, and does `claude.registered_accounts` set succeed while the old keys remain?"
  - "claudeengine/transcriptread.go and accountenv.go: does the transcript search cover `~/.claude`, the listed numbers' directories, the worktree's recorded account and a legacy `account.json` `config_dir`, and does the `default` account launch with no `CLAUDE_CONFIG_DIR`?"
  - "claudeengine/accountverbs.go RecordStatusLine: is the line `account2: [5h: 1%] [7d: 0%]` formatted per D13, shown for every launched session including default and hubs with no registered accounts, with readings recorded for default and listed numbers only?"
  - "boardcli/cli.go and runsettings.go: do upsert and promote --account accept `default`, `auto` and a positive integer as text or a JSON number, refuse anything else naming the three forms, check registration only on the owner machine, pass `refuseRunSettingsCaller`, and give the notice naming `lym claude account set` at or past Worktree-Create?"
  - "boardengine task.go, store.go, replay.go, runlock.go, ownerset.go: is `account` carried by a task, note and plain project, kept on promotion, refused on a beam project, merged by replay beside profile, free of any scope change under the run lock, and does the beam flag refuse a project holding account or run_settings with the way forward?"
  - "runprofile and configreg: do run_settings and a run profile's settings refuse `beam.account` naming the `account` field?"
  - "Scope against the decision record: do the broad deletions in claudeengine tests and the edits in battencli, boardserve, tokencount and shuttleengine/accountkeeper.go stay within the record's licensed changes, and are the Added-after-Discussion entries (per-hub registration, every session shows the line, old keys with a warning, machine-local resolution on takeover) all landed?"
  - "Tests: do the changed claudeengine and boardcli tests still check what their names state, were any assertions loosened or removed without a `Loosened-Check:` trailer, and are the record's acceptance-criteria cases covered by independently valued assertions?"
  - "docs/reference/claude-accounts.md and the change description: do they match the diff, and do they avoid naming the tooling that wrote the change?"
---

Seeded from the decision record's D4, D8, D13 and D1 plus its four added entries, and from the diff's file list.
