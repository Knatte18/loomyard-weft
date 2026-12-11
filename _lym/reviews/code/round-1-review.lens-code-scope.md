```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the goal point of the board entry that asks for it.

**Decisions.** The answer key is the decision record alone, with no `Added after Discussion` entries, so the decisions are the goal points of the board entry:
- **G1:** the sync field measures how long the oldest owed work has waited.
- **G2:** a push that carries a target's commits resets that target's `first_owed` to the first commit it did not carry, or clears it.
- **G3:** `clear.json` never again holds the field at a time that all later pushes moved past.
- **G4:** check first whether the round-window pusher settles its entry after a push that succeeded while new commits came in.

**Changes and what they trace to**
- **C1: `SyncStatus` counts from the oldest owed date.** It takes the earliest `FirstOwed` or `Landing.At` across owed entries, via a new `earliest` helper.
  - Files: `internal/pushledger/syncstatus.go:10-50`, the new `TestSyncStatus` rows in `syncstatus_test.go:19-38`, `internal/fabriccli/syncstatus.go`, and the `pushledger/doc.go:13-16` paragraph.
  - Traces to G1.
- **C2: a landed push moves `FirstOwed` to `attemptedAt`.**
  - Files: `recordAttempt` in `internal/runpusher/run.go:610-620` with its doc lines, the `Entry.FirstOwed` doc in `internal/pushledger/ledger.go:52-54`, and the new `TestRun` row `ALandedPushThatLeavesWorkOwedMovesTheFirstOwedTimeToTheAttempt` in `run_test.go:241-259`.
  - Traces to G2. It also answers G4: before this change, the round-window pusher's landed attempts left `FirstOwed` untouched, since `markOwed` (`run.go:470`) sets it only when it is zero.
- **C3: the hub-wide clear time is removed.**
  - What goes: the `clear.json` write and `anyOwed` in `Update`, `LastClear`, the `now` parameter of `Update`, and the time arguments of `RecordLanding`, `PruneLedger`, `recordFailure` and `recordDeclined`.
  - Where the call sites change: `battencli`, `beamcli`, `boardengine`, `fabriccli`, `loomcli` and `pairteardown`, plus their tests. `TestUpdate_KeepsTheClearTime` is removed.
  - Traces to G3. Once C1 stops reading the clear time, nothing reads it (grep found no reader left), so the removal follows from C1 under the repository's delete-what-is-unused rule. The signature changes across eight packages follow from the removal.
- **C4: entry reads skip `clear.json` by the name `retiredClearFileName`.**
  - Files: `ledger.go:26-28` and `:187`, and the leftover-file assertion in `TestEmptyHub_ReadsAsAnEmptyLedger` (`ledger_test.go:148-160`).
  - Follows from C3: ledgers on existing machines still hold the file, and the old skip used the removed constant.

**Each decision and the changes that build it**
- **G1:** C1.
- **G2:** C2, for pushes by `runpusher`, which covers the board's `PusherSync`, records targets and parent targets.
  - `boardengine.Sync` loops until the board is level and then removes the entry through `SettleOwedPush` (`sync.go:36-42` and `:62-79`), which is the "or clears it" half.
  - No other site sets `FirstOwed` except `markOwed`, `start.go:197` and `settleLevelEntry`, which zeroes it (grep, `run.go:470-475` and `:655`). No push path is left that carries commits without resetting or clearing the entry.
- **G3:** C1 and C3. The field no longer reads `clear.json`, and nothing writes it.
- **G4:** C2, with the check recorded in the commit message and in `_lym/landing/summary.md`.

**Findings:** none. Every change traces to a goal point or follows from a traced change, and every goal point has a change that builds it.

Tool calls: none. Throwaway repositories created: none.
