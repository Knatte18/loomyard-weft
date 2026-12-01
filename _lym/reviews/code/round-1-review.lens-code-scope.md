```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal point or added entry that licenses it, and each Goal point to the changes that build it.

**Per change → decision**

- C1. `claudeengine` accountconfig.go, config.go, template.yaml, doc.go: `registered_accounts`, numbered directories, the retired keys as `CategoryMachine`, and the once-per-file-and-key-set warning. Traces to the Goal's D4 point, the Exports point (the key in the spec), and the added entry "Old account keys read as absent with a warning".
- C2. accountenv.go: launch resolution over registered numbers, the `default` record, `statusLineAccount`. Traces to D4, D13 and the added entry "Every session shows the account line".
- C3. accountpick.go, accountkeeper.go, accountswitch.go, accountstore.go: the most-quota-left pick, the counters dropped, the darwin directory login check, `exclude` by number. Traces to D8, the Exports point (the pick over a candidate set with an exclude, the reader and login check) and "Accounts are registered per hub" (all registered numbers are candidates).
- C4. accountverbs.go: `SetAccount` takes a number, `CheckAccountNumber`, `ShowAccounts`, and `RecordStatusLine` with the D13 line. Traces to the Goal's point that `lym claude account set` takes a listed number, to D13, to D1's owner-machine registration check, and to "Accounts are registered per hub".
- C5. claudeengine.go `Prepare` and command.go `OpenLaunch` give every session the status line; settings.go doc. Traces to "Every session shows the account line".
- C6. transcriptread.go `knownConfigDirs`/`addAccountConfigDirs`. Traces to D4's transcript-search point, partly (see F1).
- C7. shuttleengine/accountkeeper.go interface (`CheckAccountNumber`, docs). Forced by C4 and C10: it is D1's registration check through the engine registry.
- C8. claudecli cli.go and doc.go help text. Forced by C4.
- C9. boardengine task.go, store.go, board.go, replay.go, runlock.go doc, ownerset.go, owners.go `EntryOwnedElsewhere`, doc.go. Traces to D1 and to the Exports point `Task.Account`.
- C10. boardcli cli.go (upsert/promote `--account`, `checks`) and runsettings.go `prepareEntrySettings`, `accountText`, `checkAccountRegistered`, notice. Traces to D1 and "Accounts are registered per hub" (the refusal at the board write).
- C11. boardcli cli.go upsert help: the `run_settings` per-task list is cut to `beam.pull_request, beam.land_notice, beam.run_watch`. Traces to nothing (F2).
- C12. configreg runsettings.go and runprofile runprofile.go/doc.go: `beam.account` refused. Traces to D1's last clause.
- C13. docs/reference/claude-accounts.md rewrite. Forced by C1, C3 and C5. The deleted `## Manual check` section traces to nothing (F3).
- C14. Test edits in claudeengine, battencli, boardserve (and write.go's `PromoteTo` arity), shuttleengines, tokencount, the boardengine test call sites, and configreg_test. All forced by the changes above.
- C15. New tests boardcli account_test.go, boardengine ownerset_test.go, the replay_test row, the store_test promote rows. Forced by D1.

**Per decision → changes**

- D4 (numbered accounts, key, retired keys, warning, transcript search): C1, C2, C6. The `account.json` `config_dir` part of the transcript search is not built (F1).
- D8 (the pick at today's sites): C3. The Goal's "the launch's pick" has no site at the base or at HEAD, so there is nothing to replace.
- D13 plus D7's last sentence (status line; readings recorded for `default` and listed numbers only): C2, C4, C5.
- `lym claude account set` takes a listed number: C4, C8.
- Exports (`claude.registered_accounts`, the registered-number reader with login check, the pick with exclude): C1, C3.
- D1 (account field): C9, C10, C12.
- Exports `Task.Account`: C9.
- Added "Accounts are registered per hub": C3, C4, C10.
- Added "Every session shows the account line": C2, C5.
- Added "Old account keys read as absent with a warning": C1.
- Added "A worktree's account is machine-local and resolved anew on takeover": no change in the diff. adoptcli already calls `PickWorktreeAccount(prime, slug, false)` when it adds a pair (internal/adoptcli/deps.go:87), so a takeover re-picks with C3's pick. That covers the entry and needs no new change.

**Findings**

- F1. Severity BLOCKING, class `scope`. Location: internal/shuttleengine/claudeengine/transcriptread.go `knownConfigDirs`/`addAccountConfigDirs`.
  - Summary: the Goal's D4 point asks the transcript search to cover "an account.json config_dir of a session launched before this change", and the diff does not build it.
  - Effect: a session launched before the deploy under an old named account's `config_dir` (such as `~/.claude-work`) is no longer found by `CarryTranscript`, `CheckResume`, the live readers or `LocateSessions`.
  - The change description owns the omission as its own design call ("The transcript search does not read `account.json`"). It is not an `Added after Discussion` entry, nor a declared unrecorded parent correction.
  - Evidence: decision-record.md `## Goal`, the D4 "Delivers:" line; transcriptread.go diff (piece 015, lines 394–464), which reads only the registration, the worktree's entry, the env module and `~/.claude`; summary.md lines 548–552.
- F2. Severity MEDIUM, class `scope`. Location: internal/boardcli/cli.go, upsert Long help, the `run_settings` line.
  - Summary: an unrequested edit cuts `beam.autonomy`, `beam.window_placement` and `beam.plan_ahead` from the list of per-task `run_settings` keys.
  - Those keys are still per task, so the help is now wrong. No Goal point and no trailer licenses the cut.
  - Evidence: 003-internal-boardcli.diff lines 308–310; internal/beamsetting/beamsetting.go:2-3 and `TaskKeys` (line 29), which still list all six.
- F3. Severity LOW, class `scope`. Location: docs/reference/claude-accounts.md, `## Manual check`.
  - Summary: the diff deletes the operator's one-time manual check (two runs, `account show`, `account set`, a resume under the other account). No Goal point asks for that.
  - The model change does not make it stale: its steps still apply with numbers in place of names.
  - Evidence: 001-docs-reference.diff lines 119–129.

No commit in the range carries a `Pattern-Departure:` trailer (`git log` output above), so none of the findings is excused.

Tool calls: none; the inherited context held everything this lens needed.
