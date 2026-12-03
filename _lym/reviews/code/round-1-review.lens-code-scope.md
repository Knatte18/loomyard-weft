```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions** (the record holds no `Added after Discussion` entries):
- G1: the farm renders as on or off, without its address.
- G2: weigh each other row of the settings table, such as the account usage and the machine name, and keep out of the rendered README a row that describes one machine.

**Changes, each traced to a decision:**
- C1 — `farmText` returns only `on` or `off` (`internal/hubgeom/beammodes.go`, and the `HubSettings.Farm` comment in `internal/boardengine/beammodes.go`). Traces to G1.
- C2 — the account rows leave the hub settings table. This deletes `HubSettings.Accounts`, `HubAccounts`, `accountRows`, `accountsLabel`, `nextAccountLabel`, `warningLabel`, `noAccountText`, `readAccounts` and the `modes.Hub.Accounts` assignment in `BeamModes`. Traces to G2.
- C3 — the doc comment edits in both `doc.go` files, on `settingsSection` and `hubSettingsTable`, and on `BeamModes` and `farmText`. Forced by C1 and C2.
- C4 — `TestBeamModes` now enables the farm and pairs a listener, expects `on`, and drops the account expectation. `TestBeamModes_AFailedReadCostsItsOwnValue` drops its account expectation. Forced by C1 and C2.
- No change traces to no decision. No `Pattern-Departure:` trailer is present, and none is needed.

**Decisions, each with the changes that build it:**
- G1: built by C1, with C3 and C4.
- G2: partly built. C2 removes the account rows, and the change description weighs the machine name with a reason it cites. Two kept values describe one machine, and the reasons given for keeping them do not hold. See finding 1.

**Findings:**

1. MEDIUM, class `scope`, at `internal/boardengine/beammodes.go:316-335` (`hubSettingsTable`). The board entry wants a value that describes one machine kept out of the README. The diff keeps two such values without excluding them or giving a reason that holds:
   - **Gate slots.** They render as read through the machine layer. The test writes `slots: 4` into the machine file and expects `GateSlots` to read `"4"` (`internal/hubgeom/beammodes_integration_test.go:96-102,140`). The change description calls gate slots a hub setting, which the code does not bear out.
   - **Window placement.** The beams' table shows the window placement set by the machine. `readDesktopPlacement` stamps it `SetBy: boardengine.MachineSubject` (`internal/hubgeom/beammodes.go:268-277`). The change description names this row as one the machine name explains, but never weighs whether the row itself belongs in the pushed README.
   - **Evidence:** the `## Design decisions` section of `_lym/landing/summary.md`, and the `## Idea` section of the decision record, at lines 13–15.
   - **Fix:** drop or weigh both values against the entry's Idea, or state in the change description why each passes despite being machine-set.

I made no tool calls and created no throwaway repositories.
