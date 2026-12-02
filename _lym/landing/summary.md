# Claude account usage goes machine-wide; the status line fills a ledger

An account's usage is now a fact of the machine, not of one hub.
A hub with no readings of its own used to pick a nearly spent account that another hub had just used up.
The status line also records which kind of session burns each account, so a later forecast can price use per kind and model.

## What changes

- Each account's usage record, its window readings and its usage-limit block, moves from the hub's `.lym` to the machine-wide
  `claude-accounts` directory under the per-user lym state directory.
  Both writers, the status line's reading and the usage-limit switch's block, write it with the same merge rule and lock as before.
  Every reader (`auto` pick, `ShowAccounts`, `AccountOverview`, the unbound-launch pick) reads it through `accountUsage` in `machineusage.go`.
- The upgrade keeps every account read and every block honored.
  An account whose machine record holds no reading takes, once, the newest per-hub reading by read time
  from every hub in the machine's hub record, and the record's `HubReadingTaken` mark stops a second take.
  A block reads as the latest of the machine record's and every hub's per-hub `BlockedUntil`.
- `lym claude statusline <account>` takes `--kind`, `--model`, `--launch` and `--activity`.
  It also runs from outside any hub, where the launch is stamped with no hub.
  - With `--launch`, it stamps the launch's entry in the machine-wide session ledger (`ledger.json`):
    account, hub, kind, model, last activity and the time of the call.
  - It then appends a sample to the account's sample log (`samples/<account>.json`): the time, each window's percentage and reset,
    and the kind and model of each launch active on the account.
  - A sample is appended only when a window changed or `sampleSpacing` (one minute) has passed.
  - Entries and samples older than 24 hours are pruned on write.
  - A call without `--launch` (a session an older build launched) merges the reading and appends no sample.
  - A call on `default` records nothing and prints the bar's line.
- Last activity is the `--activity` stamp's modification time.
  A launch with no stamp, such as an orch or an operator session, takes the newest write among the transcript named by the payload's
  `transcript_path` and the transcripts under its `subagents` directory.
  A launch whose last activity lies within `activeSpan` (ten minutes) counts as active.
- Every launch lym builds now sets this status line, with `refreshInterval` at the sample spacing, so a session whose event-driven
  runs go quiet still samples.
  That covers run sessions (`Prepare`), open sessions (`OpenLaunch`) and the operator's own session (`OperatorLaunch`),
  which gets an `operator` kind and the model from its `--model` argument.
  An open session with no board gets a settings file holding the status line alone.
  Where the running lym binary does not resolve, an open or operator session runs without the status line and logs a warning.
- The constants `activeSpan`, `sampleSpacing`, `ledgerPruneAge` and `minimumActiveTime` are named in `claudeengine/sessionledger.go`.
- `lymdirs` names the ledger file and the samples directory.
  `PATTERN-lym-files` gains a "Machine-wide state" section, and `docs/reference/claude-accounts.md` describes the shared record and the ledger.

## Design decisions

- The ledger and its sample logs are written under the ledger's one lock, and the usage record is read inside that lock,
  so samples of one account appear in lock order and stay oldest first.
- A ledger entry's last activity and call time never move back, so an out-of-order call cannot age a launch.
  An entry is pruned only when both its last activity and its newest call lie past the pruning age,
  which keeps a launch whose activity was never read from being pruned at once.
- `mergeUsage` now starts from the stored record, so a field it does not know, `HubReadingTaken` included, survives a merge.
- The status line reads only `rate_limits` and `transcript_path` from Claude Code's payload.
  Kind, model and launch ride on lym's own command line.
- The per-hub usage directory name stays in `lymdirs`, documented as the home of the older per-hub records.

The older per-hub usage records stay on disk and are still read for blocks, so a revert leaves the machine-wide files unread but harmless.
A session an older build launched keeps its old command line and is handled as a call with no `--launch`.
Every account pick on the machine reads the machine-wide record, so a fault there shifts every hub's picks.
The reach is the `AccountKeeper` interface, the `lym claude statusline` verb, `lymdirs`, and every launch's status line, the operator launch included.

## Check by hand

- `status-line kind`: in `Prepare` (`claudeengine.go`) and `OpenLaunch` (`command.go`), the kind comes from `spec.Role`,
  which is the role name.
  The kind is meant to be a run's row name for a producer, perch or fixer, `orch` for an orch.
  Check that each caller of those launches passes the row name as `spec.Role`, or the sample log records role names instead.
- `minimumActiveTime` is declared and documented in `sessionledger.go` but nothing in this change reads it yet, so it is unused for now.
- The open-session test around the status line assertion was loosened: check that `command_test.go` still pins the status line
  command's kind, model and launch for an open session that has a creel directory.
- Not run by hand: a real Claude Code session's status line against the 60-second `refreshInterval`,
  and a first read on a machine with several hubs' per-hub records.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
