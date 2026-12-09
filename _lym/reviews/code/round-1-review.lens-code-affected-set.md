```yaml
lens: code-affected-set
outcome: reported
```

The affected set is covered everywhere except one place: `AccountOrder` and its docs still describe the auto pick's order, which a task session's pick no longer follows. That gives one LOW finding.

**Per change, what it affects and whether that is covered**

1. **`holdOrchReserve` added to every task pick path.**
   - Callers updated: `admitAndReserve`, `ReserveAccount`, `ReserveLaunchRoom` (`launchroom.go:101`), `pickRow`/`resolveSetting`/`decideRow`, `SwitchAccount` and `ShowAccounts`. Covered.
   - No test file calls `resolveSetting` or `pickRow` directly, so the signature changes break no caller. Covered.
   - `AccountOrder` (`accountadmit.go:43-67`) orders candidates with `orderCandidates` alone and does not apply the hold. Two docs still describe it as the auto pick's order: the interface doc (`shuttleengine/accountkeeper.go:90`) and the package doc (`doc.go:191`). In a task worktree with the orchs' account past the reserve, both are now wrong. **Not covered** (finding 1).
   - `AdmitAccount` judges one account and is not a pick, so the hold does not apply to it.
   - `AccountOverview` serves the beam's first-orch launch check in `hubgeom/beammodes.go:324`. Orch sessions must never be held, so leaving it without the hold is correct.

2. **New `Orch` field on `accountRow` (the account file's shape).**
   - Writers: `decideRow` (reached from launch via `accountenv.go:186`, renew via `accountrenew.go:44`, and `set`/`set auto` via `accountverbs.go:61,64`). `SwitchAccount` keeps the held row's `Orch`. `restoreRow` restores the earlier row.
   - Removal: `DropAccount` callers `beamcli/deps.go:123`, `pairteardown/teardown.go:558` and `battencli/accountpick.go:34,57`.
   - Older binaries: `updateAccountFile` keeps keys `accountFile` does not declare (`accountstore.go:104-107`), which satisfies PATTERN-tolerant-records.
   - Tests: the existing prime and beam rows in `TestPrepare_SettlesTheRowAtLaunch` were updated to expect `Orch: true`.
   - No other package declares an `orch` JSON key on account rows. Covered.

3. **New `claude.pacing.orch_reserve` key.**
   - Template default 85 and range check in `resolvePacing`. The `pacing` block is classified `CategoryMachine` as a whole (`config.go:88`), so PATTERN-config-layers' rule that every key is classified holds without a new entry.
   - `TestLoadConfig` expects 85 and has a refusal row. No other `PacingConfig{` or `pacingSettings{` literal exists outside the template-backed tests.
   - The key-list docs (`docs/overview.md`, `docs/reference/claude-accounts.md` Settings) are both updated, and no other doc, stencil or spec in the repository lists the `claude.pacing` keys.
   - The key is named in full through `keyName`, which satisfies PATTERN-config-key-names. Covered.

4. **`ShowAccounts` output: the reserve line and the held last line.**
   - The other tests that read this output are `accountletters_test.go`, `accountmigrate_test.go` and the existing `ShowAccounts` subtests. None of them seeds orch rows, so the new line never appears in their output.
   - The interface doc (`accountkeeper.go:74-75`) is generic and stays true. The reference doc's `lym claude account show` bullet is updated. Covered.

5. **New pick-record refusal text.** Nothing outside the engine parses `pickedCandidate.Refusal`. Covered.

6. **Rubric checks.** There is no stencil diff and no declared PATTERN change. The commit message carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and the answer key asks for no bug fix. Nothing to flag.

**Findings**

1. **LOW · consistency** · `internal/shuttleengine/claudeengine/accountadmit.go:43`
   `AccountOrder` and the two docs describing it still claim it gives the order an auto pick takes. A task session's pick now also holds the orch reserve, which `AccountOrder` leaves out.
   Evidence: `accountadmit.go:54` (`orderCandidates` with no `holdOrchReserve`), `shuttleengine/accountkeeper.go:90`, `claudeengine/doc.go:191` ("AdmitAccount and AccountOrder give the same judgment outside the engine").
   `AccountOrder` has no production caller, so nothing breaks today, but its contract is stale.
   Fix: either apply `holdOrchReserve` in `AccountOrder`, which needs the account file and the told worktree, or narrow both docs to say the order leaves out the task-only orch reserve.

**Tool calls**
1. Grepped the docs, YAML and templates for the `claude.pacing` key lists, test callers of the changed signatures, and other readers of the `ShowAccounts` output. My context lacked searches outside the claudeengine files.
2. Read the `ShowAccounts` interface doc in `shuttleengine/accountkeeper.go`, grepped stencils and specs for `claude account show`/`claude.pacing`, and checked for `orch` JSON key clashes. My context lacked the interface docs and stencils.
3. Found the production callers of `AccountOrder`, `AdmitAccount`, `ReserveAccount` and `AccountOverview`, and read the `AccountOrder` body. My context lacked those sibling ordering paths.
4. Grepped every reference to `AccountOrder`, to confirm it has no production caller and to find the docs describing it.
5. Read `doc.go:185-195`, to quote the sentence about `AccountOrder`'s judgment, which lies outside the diff hunk.

I created no throwaway repository.
