```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything outside the touched lines that the diff's changes make wrong.

**Affected set, per change**

- **Farm text is now `on` or `off` alone (`hubgeom.farmText`).**
  - Reader: `readHubSettings` → `HubSettings.Farm` → `hubSettingsTable` farm row. Covered.
  - Tests: `TestBeamModes`, changed to enable the farm with a listener and expect `on`. Covered.
  - Docs: `docs/gate-farm.md` says nothing about the README. `docs/overview.md:523` names only a farm row. Both still correct.
  - Doc comments: `boardengine/doc.go` and `hubgeom/doc.go` updated. Covered.
- **Account rows gone from the hub settings table (`accountRows`, `HubAccounts`, `HubSettings.Accounts`, `readAccounts` and the three labels deleted, plus `noAccountText`).**
  - Code: `grep` finds no remaining Go reference. Covered.
  - Survivors: `AccountUsageLines`, `HubAccount` and `HubAccountWindow` are still used by `battencli/overviewaccounts.go:37-55`. Covered.
  - Tests: the expectations in `TestBeamModes` and `TestBeamModes_AFailedReadCostsItsOwnValue` were dropped. `boardengine/beammodes_test.go` never asserted account rows; its account cases are about the Account column. Covered.
  - Package docs: `boardengine/doc.go:186-195` and `hubgeom/doc.go:83-148` updated. `beamcli/doc.go:218-231` describes the window's accounts block and stays correct. Covered.
  - `docs/reference/claude-accounts.md:268-277`: **not covered** (F1).
  - `docs/overview.md:520-528`: **not covered** (F2).
  - Surviving `HubAccount` field doc at `internal/boardengine/beammodes.go:88`: **not covered** (F3).
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages:** there is no `Pattern-Departure:` or `Loosened-Check:` trailer. The test change narrows the expectation and loosens nothing. The `Root-Cause:` trailer names the code that wrote the address and usage, which the diff removes. Covered.
- **Stencils and specs:** none describe the README hub settings table (searched `_bolt/_lym/specs` and the repo). Nothing to cover.

**Findings**

1. **F1: the accounts reference still lists the removed account rows.**
   - Severity: MEDIUM. Class: consistency.
   - Location: `docs/reference/claude-accounts.md:270`.
   - Lines 270–276 still say the hub settings table has a row for each of the hub's accounts, with usage, resets, forecasts and stale or absent windows, plus a fresh-session row and warning rows. Line 277, "A beam's window and `lym beam status` carry an accounts block with the same accounts and facts", now points back at rows that no longer exist.
   - Evidence: `docs/reference/claude-accounts.md:268-277`, read against diff 001's removal of `accountRows`.

2. **F2: `docs/overview.md` still describes the account rows.**
   - Severity: MEDIUM. Class: consistency.
   - Location: `docs/overview.md:524`.
   - Lines 524–528 still say the Settings section has a row per Claude account registered on the rendering machine, a row naming the account a fresh auto session would take, and warning rows.
   - Evidence: `docs/overview.md:520-528`.

3. **F3: a surviving field doc still says the board files name accounts.**
   - Severity: LOW. Class: consistency.
   - Location: `internal/boardengine/beammodes.go:88`.
   - The doc on `HubAccount.Name` reads "the account as the board files name it". The board files no longer render this type. Its only reader now is the accounts block of a beam's window and status, via `battencli/overviewaccounts.go:53`.
   - Evidence: `internal/boardengine/beammodes.go:86-89`.

**Throwaway repositories:** none created.

**Tool calls**

1. `grep` across the repo for old strings (`listening at`, `Fresh session's account`, `HubAccounts{`) and for stencils or specs about the settings table. Needed to confirm nothing outside the manifest asserts the removed output.
2. `grep` for "settings table" and "hub settings" in `.md` and `.go` files, and a listing of `_bolt/_lym/specs`. Needed to find docs and tests the manifest lacked.
3. `grep` of `internal/boardengine/beammodes_test.go` and `docs/sandbox-hub.md`. Needed to check whether a boardengine render test asserted account or farm rows; the manifest did not cover that test file.
