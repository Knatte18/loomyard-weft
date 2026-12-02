---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The row name reaches no spawn site today: shuttleengine.Runner.Start takes no context, and the spawn specs are built in dozens of places (seatengine.seatSpec, the darn, drift, landing, loom and shed adapters, the gate fixer, the tackler, the webster sessions), none of which holds the row's durable name. Closing it needs a Spec field filled at each of those sites, a decision that spans modules beyond this change. The parent decides one of two things: accept that the kind is the strand's role segment and have the docs, the --kind flag help and the change description say so, or have the row name plumbed through every producer that spawns a session. Docs and the description were left as they were, so they still say row name until that call."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed hubforge hubs were not used: hubforge builds fully wired git hubs through fabriccli and its doc bars importers in that dependency set. The two subtests instead record two real hubs through hubregistry.Open and Records.Record, and give each hub the .lym-shortname file under its Bolt directory that Records.Live reads, so the hub list comes from the production path and recordedHubAccountDirs is driven."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commits, oldest first, all in `internal/shuttleengine/claudeengine` unless named.

- F2: deleted `readUsage` and its `fmt` import from `accountstore.go`; `accountstore_test.go` reads `readCacheRecord[usageRecord](usageFilePath(dir, "1"))`.
- F3 (fixed differently): removed the `hubAccountDirs` field and its branch in `knownHubAccountDirs`.
  `machineusage_test.go` records hubs through `hubregistry`, seeds the per-hub records at `fabriclayout.ClaudeAccountsDir(hub)`, and drives `recordedHubAccountDirs`.
- F4, F7, F8, F10 (`sessionledger.go`, `accountverbs.go` and their tests):
  - F4: added `minimumActiveTime` (15 minutes) beside the other pacing constants, and dropped the change description's bullet saying it was not added.
  - F7: `recordLaunch` takes `sampling bool` and reads the account's usage record under the ledger lock; `appendSample` appends nothing when the log's last sample is later.
    A new subtest `ACallOlderThanTheLogsLastSampleAppendsNothing` covers it.
  - F8: `ledgerEntry.StampedAt` is set on every call and the prune uses the later of it and `LastActivity`; the prune subtest gained an `unread` entry that must stay.
    A follow-up commit keeps `StampedAt` from moving back, as `LastActivity` already did.
  - F10: dropped the two subtests; every row of `TestClaude_RecordStatusLine` asserts no ledger and no sample log.
- F5, F11 (`command.go`, `command_test.go`, `doc.go`):
  - F5: `checkOpenCreelFiles` compares the status line command exactly, with kind `explore` and model `default`, which every board row's spec gives.
  - F11: an open session with no board directory gets a `settings.json` under `dir` holding the status line alone, named by `--settings` on both lines.
    A first commit passed the JSON inline; a self-check fork showed pwsh would strip its embedded quotes, so a follow-up commit writes the file instead.
    When the running lym binary does not resolve, that open writes nothing and runs without the status line, as the operator path does.
    `doc.go` and the `OpenLaunch` doc say so.
  - Two assertions changed with it: the `fresh line` row no longer bans `--settings`, and its commit carries a `Loosened-Check:` trailer.
    The `no model or effort adds neither flag` row was narrowed in that same commit and restored in the follow-up.
- F6 (`accountmigrate_test.go`): compares the whole record of account 2 with `reflect.DeepEqual`, `usageRecord{HubReadingTaken: true}` for a registered account 2 and `usageRecord{}` otherwise, with an empty `Windows` map read as nil.
- F9: `fabriclayout.ClaudeAccountsDir` doc names the per-hub usage records an older build wrote; `shuttleengine.Worktree.AccountDir` says the same.
- F12, F13 (`statusline.go`): `statusLineRefreshSeconds` is a constant; `operatorStatusLineArgs` logs a Warn when the operator's arguments carry `--settings`.
  Claude Code's handling of a repeated `--settings` was not verified.

## Gate repair

A gate pass found comment lines that reached 120 characters or wrapped mid-sentence, in `hubpaths.go`, `command.go`, `command_test.go`,
`doc.go`, `sessionledger.go` and `worktree.go`.
Each was split at a sentence boundary or reworded shorter, with no change to meaning, and committed as a repair of those comments.

## Red-checks

Each break was made in the working tree after the commits, run through `lym gate test ./internal/shuttleengine/claudeengine`, then restored; `git diff` was empty afterwards.

- `kind` in `OpenLaunch` set to a literal: the four board rows of `TestOpenLaunch` failed on the exact status line command (F5).
- The `last.At.After(sample.At)` guard disabled: `ACallOlderThanTheLogsLastSampleAppendsNothing` failed (F7).
- The prune using `LastActivity` alone: `EntriesAndSamplesPastTheirAgeArePruned` failed on the `unread` entry (F8).
- The hub account directory path made wrong: both D6 subtests of `TestClaude_UsageIsMachineWide` failed (F3).
- `RecordStatusLine` stamping the ledger with no launch: the rows of `TestClaude_RecordStatusLine` failed on the ledger and sample log (F10).

Not red-checked: the F6 migration check, since no small break of the migration makes it seed account 2 from the retired record; and the F11 settings-file follow-up, which passed the package gate but was not broken separately.

## Self-check

Four forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, MEDIUM, `doc.go` says an opened session outside a hub writes no settings: fixed (`doc.go` reworded).
- fix-consistency, LOW, `doc.go` ledger entry sentence omits the call time: fixed.
- fix-consistency, LOW, `ledgerPruneAge` doc names last activity alone: fixed.
- fix-proposal, MEDIUM, inline JSON through pwsh quoting: fixed with my own change, a settings file under `dir`.
- fix-proposal, MEDIUM, a no-board open refuses when lym does not resolve: fixed, it warns and runs without the status line.
- fix-proposal, LOW, `minimumActiveTime` unused: no change; the reviewer's F4 asks for exactly this constant, and the repository's lint configuration was not found, so the claim could not be checked.
- fix-proposal, LOW, an entry with neither stamp nor activity is pruned at once: no change; the ledger is introduced by this change, so no earlier build wrote such an entry.
- fix-proposal, LOW, F6 expectation leans on a non-nil empty map: fixed, the empty map reads as nil.
- fix-code-correctness, LOW, no-board open refuses on an unresolved lym: same as the fix-proposal finding above, fixed.
- fix-code-correctness, LOW, inline JSON untested under pwsh: fixed by the settings file.
- fix-code-correctness, LOW, `StampedAt` can move back: fixed.
- fix-affected-set, LOW, `doc.go` still says no `--settings` without a board: fixed.
- fix-affected-set, LOW, `Worktree.AccountDir` doc names usage records: fixed.

## Disputed

None.

## Deferred

- F1, see the frontmatter: the row name needs a `Spec` field filled at every session spawn site, or a decision to keep the role segment as the kind and correct the docs, flag help and change description.
  The parent decides which.

## Rulings

None.
