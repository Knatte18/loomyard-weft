```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions.** These are the Goal points. The record has no `Added after Discussion` entries.
- **G1:** Migrate the retired `claude.accounts` and `claude.account_pins` when `registered_accounts` is empty. Register each `~/.claude-account<n>` and keep its windows. Seed each account's usage at registration.
- **G2:** Pick the account whose quota would go unused first. Weigh headroom against time to reset for both the five-hour and seven-day windows. Count a window the plan lacks as unlimited. Show the pick's reason in `lym claude account show`.
- **G3:** Show the README Settings hub values as table rows instead of a loose line:
  - gate slots, and the farm on/off with its host;
  - each registered account with its number, five-hour and seven-day use, reset times, the age of the reading, and the account a new worktree gets now;
  - a warning row when no account is registered or a retired key is still set.
- **Out of scope:** a per-entry account column.

**Changes, and the decision each traces to**
- **C1:** `accountmigrate.go`, plus `loadAccountConfig` swapped in at Prepare, PickAccount, SwitchAccount, SetAccount, CheckAccountNumber, ShowAccounts and RecordStatusLine (`accountkeeper.go`, `accountswitch.go`, `accountverbs.go`, `claudeengine.go`). Traces to G1.
- **C2:** `accountconfig.go` refactor: `retiredKeysHeld`, `heldRetiredAccountKeys` and `retiredAccountKeysText` are split out of the warning. Forced by G3's retired-key warning row.
- **C3:** `accountpick.go` (`quotaExpiry`, `expiringQuota`, `soonestExpiring`, `nextAutoPick`, `minimumResetLead`) and the new ShowAccounts per-account text and last line. Traces to G2.
- **C4:** The `ReadAt` stamp: `usageWindow.ReadAt`, the stamp in `parseStatusLine`, and the ReadAt branch in `mergeUsage`. Traces to G3 (the age of the reading).
- **C5:** The `shuttleengine.AccountKeeper.AccountOverview` types and the Claude implementation in `accountverbs.go`. Traces to G3 (account rows, next account, warnings).
- **C6:** Board side: `boardengine/beammodes.go` (hub settings table, account rows), `hubgeom/beammodes.go` (`readAccounts`, `farmText`, Farm read), `gateslot.FarmKey`, and `BoardSettingKeys` gaining `farm`. Traces to G3. The `BoardSettingKeys` addition is forced by the farm row needing a re-render.
- **C7:** Wording and docs: `beamsetting.go`, `claudecli/cli.go`, the dobby `template.yaml`, the claude `template.yaml`, `docs/reference/claude-accounts.md`, and the three `doc.go` files. Forced by C1, C3 and C6.
- **C8:** Tests: `accountmigrate_test`, `accountpick_test`, `accountverbs_test`, `accountkeeper_test`, `hubgeom beammodes_integration_test`. Forced by C1 through C6.

**Decisions, and the changes that build each**
- G1: C1 (seeding only partly, see finding 1).
- G2: C3, plus C7 wording.
- G3: C2, C4, C5, C6.
- Out of scope: no per-entry account column is added, and no unrelated setting is touched.

**Findings**

1. **LOW, scope.** `internal/shuttleengine/claudeengine/accountmigrate.go:290-295` (`seedMigratedUsage`).
   - **Summary:** G1's "Seed each account's usage on registration" happens only when the engine is told an account directory.
   - **Evidence:**
     - The early return is at diff piece 009, lines 291-295.
     - `internal/boardcli/cli.go:98` builds a keeper with `shuttleengine.Worktree{}` and calls `CheckAccountNumber`.
     - `CheckAccountNumber` now migrates through `loadAccountConfig` (piece 010, lines 17-22).
   - **Effect:** If that caller migrates first, the retired keys are removed with no seeding. A later caller cannot seed, because the migration does not run again once `registered_accounts` is non-empty (piece 009, line 201). So the goal point is only partly built.
   - **Fix:** Skip the migration while `c.worktree.AccountDir` is empty, so the first caller that knows the directory migrates and seeds together.

No other change lacks a trace, and every other Goal point is built.

I made no tool calls and created no throwaway repositories.
