# Keep Claude account usage machine-wide, with a session ledger

## What changes

An account's usage is now a fact of the machine, not of one hub.
A hub that never ran a session on an account used to have no readings of its own, so its pick could choose a nearly spent account.

### Usage records and limit blocks are machine-wide

- Each account's usage record, its window readings and its usage-limit block, moves from the hub's `.lym/claude/usage/<n>.json` to `usage/<n>.json` in the machine-wide Claude account directory.
  That directory is `claude-accounts` under the per-user lym state directory, beside the account registry.
- Every hub's status line writes the reading there, and every hub's usage-limit switch writes the block there, with the same merge rule and lock as before.
  The switch now records the block even for an engine told no worktree.
- Every reader reads it: the launch pick, `PickAccount`, `ResolveAccount`, `SwitchAccount`, `lym claude account show` and the account overview (`accountUsage` in `internal/shuttleengine/claudeengine/machineusage.go`).
- The first read of an account whose machine-wide record holds no reading takes, once, the newest per-hub reading by its read time.
  It looks in the account directory of every hub the machine's hub record (`hubregistry.Records.Live`) names, and in the told worktree's own.
  The record then carries `hub_reading_taken`, and the per-hub readings stay unread after that.
- An account's block reads as the latest of the machine-wide block and every such hub's per-hub block, so an account blocked at the upgrade is not picked again before its reset.

### The status line records which kind of session burns each account

- Every launch's status line is now `lym claude statusline <n> --kind <kind> --model <model> --launch <id>`, plus `--activity <path>` for a run.
  - `kind` is the spec's role, which is a run's row name or `orch`; else its agents.yaml role; else `session`.
  - The operator's own `lym claude login` and `lym claude run` sessions record `operator`.
  - `model` is the model key the launch resolved, or `default` when it names none.
  - `id` is the session id, or for an operator session a newly minted id.
- A run passes its activity stamp, which its PostToolUse, PreCompact and PostCompact hooks touch, a fork's tool calls included.
- Every status line entry sets `refreshInterval` to 60 seconds, the sample spacing.
  The event-driven runs can go quiet while a session's forks work.
- The operator's session gets the status line through a `--settings` JSON argument ahead of the operator's own arguments.
- A call naming its launch merges the reading and stamps the launch in the machine's session ledger, `ledger.json`.
  The entry holds the account, the hub path, the kind, the model and the last activity, and the last activity never moves back.
  - The last activity is the activity stamp's modification time.
  - A launch with no stamp, such as an opened session or an operator session, uses the newest write of the payload's `transcript_path` and of that session's `subagents/*.jsonl`.
- With a reading the call then appends a sample to `samples/<n>.json`: the time, each window's percentage and reset, and the kind and model of each launch on the account whose last activity lies within ten minutes.
  A sample is appended only when a window changed or a minute has passed since the last one.
- Ledger entries and samples older than 24 hours are pruned on write.
  The sample log is written only while the ledger's lock is held.
- A call without `--launch`, from a session an older build launched, records the reading alone.
  A call on `default` records nothing and prints the bar's line.
- `lym claude statusline` now runs outside every hub, building its keeper over no config directories.
  It stamps the launch with no hub there.
- The span, the sample spacing and the pruning age are the named constants `activeSpan`, `sampleSpacing` and `ledgerPruneAge` in `internal/shuttleengine/claudeengine/sessionledger.go`.
- `shuttleengine.AccountKeeper.RecordStatusLine` takes a `StatusLineCall` that carries the account, launch, kind, model, activity stamp, hub and payload.

### Names and docs

- `internal/lymdirs` names the ledger (`ClaudeLedgerFileName`) and the sample directory (`ClaudeSamplesDirName`) under `ClaudeRegistryDirName`.
- `PATTERN-lym-files` now covers machine-wide state under the user state directory, with a new section in `pattern/PATTERN-lym-files.md`.
- The package docs of `claudeengine`, `claudecli` and `lymdirs` and `docs/reference/claude-accounts.md` describe the machine-wide record, the ledger and the samples.

## Design decisions

- The engine's test seam `registryDir` becomes `stateDir`, the per-user lym state directory.
  The registry, usage records, ledger and samples sit under it beside the hub record.
  A test on a temporary state directory therefore reads no real hub record.
- The told worktree's own account directory always counts as a hub for the one-time take and the per-hub block, whether or not the hub record lists it.
- The sample's windows are the merged machine-wide record's, not the single payload's, so two sessions on one account sample the same account state.
- The ledger's hub is the hub's path, which is unique on the machine, read from the status line's working directory.
- When the running lym binary does not resolve, an operator session starts without the status line and the gap is logged.
  Refusing the session over a missing reading would cost more than the gap.
- D8's minimum active time is not added here.
  No code in this change reads it, and the forecast that reads it will define it beside its other pacing values.
- An opened session with no hub board directory still writes no settings file, so it gets no status line, as before this change.

## To check by hand

- On a machine with sessions in two hubs, confirm that `lym claude account show` in either hub shows the same windows.
  Also confirm that `~/.local/state/lym/claude-accounts/ledger.json` (or the platform's per-user state directory) gains one entry per running session.
- Confirm that a session started by `lym claude run` shows the status bar and appears in the ledger with kind `operator`.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

Sessions launched by this build carry the new status line command in their settings.
A build without this change refuses `--kind`, `--model`, `--launch` and `--activity`, so after a revert those sessions record no usage until they are relaunched.
A revert also leaves the machine-wide records unread and the per-hub records stale from the landing on.
The blast radius spans every account pick, the usage-limit switch, `lym claude account show`, the account overview and every launch's status line.
