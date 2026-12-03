---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:270
    summary: The accounts reference still says the README's hub settings table has a row per account with usage, resets and forecasts, a fresh-session row and warning rows, all of which the diff removes.
    fix: "In docs/reference/claude-accounts.md, in the `## What the views show` bullet that opens `The README's Settings table shows` (lines 268-276), delete the sentences from `The hub settings table under it has a row for each of the hub's accounts` through `with the list empty they are every registered account.` Keep the Account and Tasks' account column sentence. Rewrite the next bullet (line 277), which now points at rows that no longer exist, to state its content directly: `A beam's window and lym beam status carry an accounts block for each of the hub's accounts registered on this machine, named by letter and number such as A, B [1]: each window's use, reset, reading age and forecast, a stale or absent window, a usage limit's block, the account a fresh auto session gets now and why, and warning rows`, moving the sentence about `claude.account_letters` limiting the accounts onto that bullet, and add that the board README shows none of it because the README may be pushed to a public remote."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:524
    summary: The overview still says the README's Settings section has a row per Claude account, a fresh auto session's account row and warning rows, which the diff removes.
    fix: "In docs/overview.md, delete lines 524-528, from `It also has a row per Claude account of the hub registered on the rendering machine,` through `or a retired account key or pacing target is still set.`, and in their place add one line saying the farm row reads on or off alone and the table holds no farm address and no account usage, since the README may be pushed to a public remote; account usage shows in a beam's window and `lym beam status`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/beammodes.go:88
    summary: The surviving HubAccount.Name field doc still says the board files name the account, though no board file renders HubAccount any more.
    fix: "In internal/boardengine/beammodes.go, change the doc on HubAccount's Name field from `// Name is the account as the board files name it: its hub letters and its number.` to `// Name is the account as its usage lines name it: its hub letters and its number.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:24
    summary: The change description calls gate slots a hub setting, but the row renders the value as read with this machine's override, which the test itself sets through the machine file.
    fix: "In _lym/landing/summary.md, `## Design decisions`, replace the bullet `Gate slots, the intake row, the default recipe and the default run profiles are hub settings, so they stay.` with two bullets: `The intake row, the default recipe and the default run profiles are hub settings, so they stay.` and `The gate slots row stays: it is a slot count, which tells a reader nothing private about the machine, and the As read on line names whose override it may carry.`"
---

### [MEDIUM] The accounts reference still describes the removed account rows

**Location:** `docs/reference/claude-accounts.md:270`
**Issue:** Lines 270–276 describe the hub settings table's account rows: usage per window, resets, forecasts, the fresh session's account and the warnings.
The diff deletes `accountRows` and `HubSettings.Accounts`, so the README renders none of them.
Line 277 then defines the beam window's accounts block as "the same accounts and facts", which leans on the deleted rows.

### [MEDIUM] The overview still describes the removed account rows

**Location:** `docs/overview.md:524`
**Issue:** The Settings section's description still lists a row per Claude account, a row naming a fresh auto session's account and warning rows.
None of them render after the diff.

### [LOW] HubAccount.Name's doc still names the board files

**Location:** `internal/boardengine/beammodes.go:88`
**Issue:** `HubAccount` now feeds only `AccountUsageLines`, called from `internal/battencli/overviewaccounts.go`, for the window and status accounts block.
The field doc says "as the board files name it", a claim the diff makes false.

### [LOW] The change description's gate slots reason does not match the code

**Location:** `_lym/landing/summary.md:24`
**Issue:** The gate slots value is read through the prime's stack including this machine's layer.
`TestBeamModes` writes `slots: 4` into the machine file and expects `GateSlots` `4` (`internal/hubgeom/beammodes_integration_test.go:102`, `:140`).
Calling it a hub setting misstates why the row stays.
The row itself is acceptable: a slot count discloses nothing about the machine.

## Rejected

- code-scope finding 1, the window placement part: the change description weighs it explicitly, keeping it because the `As read on` line explains machine-set values. A window placement mode discloses nothing about the machine, and the Idea's concern, a public remote, is about details such as the listener address and account usage. Weighing it is the record's ask, and the writer did.
- code-scope finding 1, the gate slots part as a scope gap: the same reasoning holds, since a slot count is not machine-identifying. The inaccurate reason the change description gives is kept as F4.

## Focus notes

- Docs: `docs/gate-farm.md` says nothing about the README and stays correct. `docs/reference/claude-accounts.md` and `docs/overview.md` do not (F1, F2).
- Remaining rows: the machine name line, gate slots, hub max runs, window placement, the Account and Tasks' account columns (a letter and number only), intake and default profiles. None carries an address, usage or reset times. The machine name is in the render's input as `primeOwner` (`internal/boardengine/render.go:110`).
- Other pushed board files: `board.html`'s entry heads show the account letter and number only (`internal/boardengine/doc.go:176`). Nothing else reads `HubSettings.Farm` (grep of `internal`), so the address no longer reaches any board file.
- Removal completeness: no Go reference to the deleted symbols is left. `internal/beamcli/doc.go:218-231` describes the window's block and stays correct. The one stale field doc is F3.
- Tests: `TestBeamModes` compares the whole `BeamModes` with `Farm` `on` against a paired `0.0.0.0:45027` listener, so the address coming back fails it. Account usage cannot reach the README, because `HubSettings` no longer holds it.
- Change description: the claims about the beam window, `lym beam status`, the Account column and the machine name hold in the code. Door `two-way` holds: the diff changes human-read README rows only, and no binary reads them. Blast radius `board` covers it.
