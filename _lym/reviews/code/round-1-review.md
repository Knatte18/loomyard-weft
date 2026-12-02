---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/board.go:425
    summary: The board.html page that lym board open serves live shows each entry's own account field, not the resolved setting or auto → B that D14 asks of board.html; only the rendered board-data.js carries the resolved cell.
    fix: "Two choices for the run's parent. (a) Accept the gap: the live page keeps the entry's own account field, as the change description's Design decisions section argues on cost, and a board note files the live page's resolved account as later work. (b) Build it: in `Board.View` (internal/boardengine/board.go:423-436), read the installed BeamModes reader the render already uses and pass its result to `buildView` in place of `nil`, so `ViewEntry.Account` carries the resolved cell on the live page too; that reader's cost per request is unverified, since its call site in render.go was not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountrow.go:217
    summary: For a task worktree the unregistered-letter refusal names `lym claude account set <auto|letter>` as the way forward, but `set auto` now resolves the hub's chain again and hits the same refusal when the entry, task_account or account above the task names that letter.
    fix: "In `unregisteredRefusal` (internal/shuttleengine/claudeengine/accountrow.go:216-224), change the task worktree's `move` text so it names ways that work under the pin rules: pin the worktree to another letter with `lym claude account set <letter>` run in the worktree, or change the account the hub gives the task, its entry's account with `lym board upsert` or beam.task_account in the beam.yaml of the prime or the beam above it. Keep `set auto` only as the way off a pinned letter. Update the assertion of `ATaskRowOnADroppedNumberIsRefusedNamingTheWaysForward` in accountrow_test.go if it pins the old text; that it still fails once the refusal breaks is unverified."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/runsettings.go:117
    summary: "The account-change notice of a board upsert still says the running worktree keeps its account and that `lym claude account set` in the pair moves it; now an unpinned task's next launch takes the new account by itself, and `set <letter>` pins the task over every later entry change."
    fix: "Rewrite the `accountNotice` text at internal/boardcli/runsettings.go:117 to say that the change of the entry's account reaches the running pair at its next Claude launch, that a session already running keeps its account, and that a pair pinned with `lym claude account set <letter>` keeps its pin until `lym claude account set auto` is run in the pair."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/engineworktree_integration_test.go:92
    summary: No test fails if `worktreeAccount` stops passing a task's pin into the chain, or passes it for a beam or the prime; the engine tests use a stub that honours the pin itself, and a broken wiring would leave decideRow writing a row marked pinned to another letter.
    fix: "In `TestEngineWorktree` (internal/hubgeom/engineworktree_integration_test.go), besides the existing `got.Account(\"\")` call, call `got.Account(\"B\")` for each row: for the task row assert Value `B` and Place `the account pin of the task's worktree on this machine`; for the beam and prime rows assert the same value and place the `Account(\"\")` call returns. Unverified: the table's row fields and whether a task row exists in it, since only the diff hunk around line 92 was read."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountverbs.go:189
    summary: "`lym claude account show` labels the resolved account `beam.account` even when the pin or a place's beam.task_account decided it, such as `beam.account 1, set in the pin`, and the claudecli group help still says show prints the beam.account the worktree follows."
    fix: "In `ShowAccounts` (internal/shuttleengine/claudeengine/accountverbs.go:186-193), print the resolved line as `account <value>, set in <place>` for a task worktree, keeping `beam.account` for the prime and a beam, and update the expected line in `TestClaude_ShowAccounts` to match. In internal/claudecli/cli.go:42-43, change `the beam.account it follows` to `the account setting it follows and where it is set`."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubgeom/doc.go:75
    summary: The hubgeom package doc says BeamModes reads beam.autonomy, beam.pull_request, beam.window_placement and beam.account, and that EngineWorktree's closure reads `beam.account`; it lacks beam.task_account, the per-entry accounts, ListedAccounts and the pin.
    fix: "In internal/hubgeom/doc.go, add beam.task_account to the BeamModes paragraph at line 75 and say it also reads the account each open task and note uses through ListedAccounts; at lines 102-104, say EngineWorktree's closure resolves a task's account from its pin, else its chain, and the prime's or a beam's orch account from its own beam.account, else the nearest above."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/tasksetting.go:49
    summary: The TaskSettingPlace.Absent doc and the PATTERN-config-layers background's absent-beam bullet name only beam.account, while a beam.task_account lookup and an orch's walk now stop at an absent beam too.
    fix: "In internal/dobbyengine/tasksetting.go:49, say the lookup passes an absent beam over for every key but the two account keys, which it refuses with an *AccountBeamAbsentError. In pattern/PATTERN-config-layers.md:139, open the bullet with `beam.account` and `beam.task_account` are the exception to the pass."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/configreg/runsettings.go:43
    summary: The PrepareRunSettings doc and runprofile's package doc describe the refusal of beam.account alone, while RefuseAccountSetting now also refuses beam.task_account with a way forward naming the prime's or a beam's beam.yaml.
    fix: "In internal/configreg/runsettings.go:43, add that beam.task_account is refused naming the prime's or a beam's beam.yaml that sets it. In internal/runprofile/doc.go:9-10, say a block never sets beam.account or beam.task_account, and that beam.task_account is set only in the prime's or a beam's beam.yaml."
---

### [MEDIUM] The live board page shows each entry's own account

**Location:** internal/boardengine/board.go:425

**Issue:** D14 asks that `board.html` show a task's resolved setting and, for a task with a row on the rendering machine, the latest session's letter.
The rendered `board-data.js` does.
`Board.View` passes `nil` modes to `buildView`, so the page that `lym board open` serves through `/api/board` shows only the entry's own `account` field.
The change description calls this a design decision made on cost, but the record carries no entry that accepts it, so the parent decides.
I found this in my own review as well as the code-scope lens did.

### [MEDIUM] The unregistered-letter refusal names `set auto`, which now fails the same way

**Location:** internal/shuttleengine/claudeengine/accountrow.go:217

**Issue:** `SetAccount("auto")` now settles the row in fresh mode through `c.accountSetting` (accountverbs.go:58-60), so it resolves the same letter from the hub's chain.
When the task's entry, or a place's `task_account` or `account`, names a letter whose number this machine does not register, `set auto` is refused exactly as the launch was.
The refusal's way forward therefore points at a step that fails again.

### [MEDIUM] The board upsert's account-change notice describes the old row behaviour

**Location:** internal/boardcli/runsettings.go:117

**Issue:** The notice says the running worktree stays on its account and that `lym claude account set` in the pair moves it.
After this diff, an unpinned task resolves its account at every launch (accountrow.go:126-140), so it follows the entry change at its next launch.
`set <letter>` now pins the pair, and the pin overrides every later entry change, so following the notice's advice gives the opposite of what the operator asked for.

### [MEDIUM] The pin's wiring through hubgeom has no test

**Location:** internal/hubgeom/engineworktree_integration_test.go:92

**Issue:** `worktreeAccount` sets `chain.Pin` only for a task (engineworktree.go:58-60).
`TestEngineWorktree` calls `Account("")` only, and the claudeengine tests stand in `toldAccountSetting`, which honours the pin itself.
If the wiring broke, `decideRow` would still mark the row pinned (accountrow.go:140) while writing the chain's letter as its value, which silently rewrites the operator's pin.

### [LOW] `account show` labels every resolved account beam.account

**Location:** internal/shuttleengine/claudeengine/accountverbs.go:189

**Issue:** The resolved line uses `accountSettingKeyName`, `beam.account`, whatever decided the value.
The updated test expects `beam.account 1, set in the pin`.
A task under a beam's `task_account` reads as `beam.account C, set in <beam>/beam.yaml`, which names the wrong key.

### [LOW] The hubgeom package doc misses task_account and ListedAccounts

**Location:** internal/hubgeom/doc.go:75

**Issue:** The doc still lists the four settings BeamModes read before, and still says EngineWorktree's closure reads `beam.account`.
The diff adds `beam.task_account`, the per-entry accounts, the exported `ListedAccounts` and the pin.

### [LOW] The absent-beam docs name beam.account alone

**Location:** internal/dobbyengine/tasksetting.go:49

**Issue:** `lookupAccountWithPlace` serves both account keys and stops at an absent beam for either.
The field doc and the PATTERN background bullet still describe the stop as beam.account's alone.

### [LOW] The run-settings refusal docs miss beam.task_account

**Location:** internal/configreg/runsettings.go:43

**Issue:** `RefuseAccountSetting` now refuses `beam.task_account` first, with its own way forward.
The `PrepareRunSettings` doc and `runprofile/doc.go` still describe only the `beam.account` refusal.

## Rejected

- The code-correctness lens's `ShowAccounts` label finding and the code-affected-set lens's F5 describe the same defect, so they are merged into F5.
- `TestRenderToDisk_ShowsTheAccounts` checks that `ViewerPage()` contains `entry.account`. That is a check of the page's script code, not of static prose. A tier0 test cannot run the page's script, so the check is no economy finding.
- `decideRow` drops the pin of a row that is no longer usable. A row that is not usable already counts as no row throughout the engine, so this is no new defect.
- The declared PATTERN-config-layers change lands: `PATTERN.md` and the background's summary line held the declared text at the base, and the diff adds `beam.task_account` to the background's per-task section.
