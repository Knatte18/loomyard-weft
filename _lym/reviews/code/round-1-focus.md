---
round: 1
focus:
  - "Docs against the new table: read docs/reference/claude-accounts.md (the views section, near its account of the README's Settings table), docs/overview.md and docs/gate-farm.md, and settle whether any text still describes the removed account rows or the old farm text. The diff changes only Go files."
  - "Weighing of the remaining rows: for each value the Settings section still renders (the machine name line, gate slots with the machine override, hub max runs, window placement set by the machine, the Account and Tasks' account columns, intake, default profiles), settle against the board entry's Idea whether it describes one machine, and whether the reasons the change description gives for keeping it hold in the code."
  - "Other pushed board files: settle whether any other rendered or committed board output that reaches the Bolt remote (board.html, board files' headers and mode lines, entry tables) still carries the farm listener address or account usage, reset times or warnings."
  - "Removal completeness: after HubSettings.Accounts, HubAccounts and readAccounts are deleted, check surviving doc comments, constants and package docs in internal/boardengine, internal/hubgeom, internal/battencli and internal/beamcli for claims that the board files still show accounts or usage."
  - "Tests: settle whether TestBeamModes would fail if the listener address came back into the farm text, and whether any test guards the absence of account usage in the rendered README."
  - "Change description: check its claims against the code, including that account usage still shows in a beam's window and lym beam status, that the machine name is already in the pushed board data, what the entry tables' Account column shows, and the Merge danger door and blast radius."
---

The range removes the account rows from the hub settings table and reduces the farm row to on or off.
