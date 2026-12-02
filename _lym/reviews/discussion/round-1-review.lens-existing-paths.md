```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced each account state the record changes through the code that already writes or reads it.

**Paths traced, per decision**

- **D1 (legacy number read, walk rename)**
  - `hubreconcile` walk on beam.yaml and the entry `account` field: survives.
  - Rows in the hub's `.lym` account file still hold numbers (`accountRow.Value` "2"), and no walk reaches them: **breaks**, see F1.
- **D2 (registry)**
  - `accountmigrate` writing `registered_accounts` and seeding per-hub usage: survives, since D2 redirects it.
  - `checkAccountLayers` retired-key warning: survives.
  - Transcript reader's known directories (registered plus retired): survives.
- **D6 (machine-wide usage)**
  - `RecordStatusLine` writer, `SwitchAccount`'s `recordBlocked` (per-hub `AccountDir`) and `pickRow`'s `readUsage(AccountDir)`: survive, since D6 names every writer and reader.
  - The board and overview account listings: survive under D15.
- **D7 (status line form)**
  - `Prepare` rewrites settings, the status line and `account.json` on every launch, the usage-limit relaunch included (`accountrelaunch.go:263` calls `Prepare`): survives.
  - Reed's replay of a stored line reuses the old settings file and its old status line: survives, as D7's "call without --kind" case.
- **D9 (pick per launch, resume on the run record)**
  - `resumeConfigDir` and `launchConfigDir` read the row: survives, since D9 moves them to the run record.
  - `SwitchAccount` moves only a row whose Value is `auto`: **breaks**, see F1.
  - Creation pick through `ResolveWorktreeAccount` → `PickAccount` (rowFresh or rowKeep) writes a row: **breaks**, see F1.
  - Launch `settleRow(rowAtLaunch)` writes the row for every setting: **breaks**, see F1.
- **D11 (hand-set row is a pin over the chain)**
  - `decideRow` keeps any usable task row at launch, whoever wrote it: **breaks**, see F1.
- **D12 (orch launched account check)**
  - `account.json` written by `Prepare`; an older orch records `default`: survives, since D12 fails such an orch.
- **D13**
  - `SetAccount` refuses the prime and a beam today: survives, since D13 changes that on purpose.
- **D14**
  - `boardcli` account listing and `hubgeom` beam modes read rows: survive, under D14's display rule.
- **Row removal**
  - `pairteardown.dropAccountRow` and batten's `dropWorktreeAccountRow` delete the row: survive, since a pin's life already ends with its worktree today.

**Findings**

- **F1 — BLOCKING — design — D9 / D11 (`decision-record.md`, D9 "A task worktree's row set by hand … is a pin"; D11 "A task's account is its worktree row set by hand")**
  - Summary: the stored row cannot tell a hand-set pin from a row that lym's own paths write, so the "pin" rule misreads every row those paths leave.
  - Evidence: `accountRow` holds only `Value` and `Account` (`internal/shuttleengine/claudeengine/accountrow.go:18-23`). Rows are written by:
    - every launch: `settleRow(rowAtLaunch)` writes `{Value: setting, Account: n}` for a fixed setting (`accountenv.go:96`, `accountrow.go:64-86`, `resolveSetting` at `accountrow.go:157`);
    - worktree creation and rebuild: `battencli.ResolveWorktreeAccount` → `PickAccount` (`internal/battencli/accountpick.go:30-40`, `claudeengine/accountkeeper.go:24-37`);
    - the usage-limit switch: `SwitchAccount`, which "writes that account into the row, which keeps auto" (`accountswitch.go:17-28`).
  - `decideRow` already keeps any usable task row at launch, whoever wrote it (`accountrow.go:92-100`).
  - Consequences:
    - After the upgrade, every task whose row a launch or creation wrote from its entry's number reads as hand-pinned.
    - A later change to the entry's `account`, a beam's task_account, or D13's move never reaches that task.
    - The D1 walk never renames those row Values, which stay numbers.
    - `SwitchAccount` still decides "auto" from the row's Value, not from the resolved setting.
  - The record says neither what marks a row as hand-set nor how an older build's row reads.
  - Fix: state the row's new shape: a field that marks a hand pin, or pins kept apart from pick records. State how an older row reads (as no pin), and that the creation, launch and switch paths write only the pick record.

Tool calls (5; no throwaway repositories created):
1. `accountrow.go` 60–200 and `accountswitch.go` header: the row decision and the switch were not in my context.
2. Grep for row and launched-record readers, plus callers outside the engine: needed every path that touches the row.
3. `pairteardown`, `battencli/accountpick.go`, `shuttleengine/hold.go`, `accountrelaunch.go`, `accountkeeper.go`: the external writers and readers of the row and block.
4. `resume.go` and the writers of the status line and `account.json`: needed to see whether a resume or relaunch rewrites them.
5. `Prepare` excerpts and the relaunch's `Prepare` call: needed to confirm a relaunch rewrites the settings and `account.json`.
