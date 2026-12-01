---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/resume.go#resumeConfigDir
    summary: A resume carries the transcript into the account the row names before the launch, but the launch then settles the row to another account and exports that directory, so the resumed session finds no transcript.
    fix: "In internal/shuttleengine/claudeengine/accountrow.go, move the decision inside settleRow's updateAccountFile closure (the switch over holds, mode and worktree.Kind, calling checkHeldRow or setting plus resolveSetting) into a method that takes the decoded accountFile, the registered accounts, the mode and the setting func and returns the row, writing nothing; settleRow's closure calls it and then stores the row as now. Add a read-only method beside rowConfigDir in accountenv.go that loads claude.yaml with LoadConfig(c.dirs), reads the file with readAccountFile, runs that decision with rowAtLaunch and c.accountSetting for a told worktree with an AccountDir (default otherwise), and returns accountLaunch(row.Account)'s ConfigDir; make resumeConfigDir call it in place of rowConfigDir, falling back to rowConfigDir when the decision refuses, since the launch then refuses itself. Leave resolvedConfigDir and addAccountConfigDirs on the row as they are. Add a row to TestClaude_CarryTranscript in resume_test.go: a prime worktree told beam.account 2 holding the row {1,1}, its transcript under account 1, where CarryTranscript copies it under account 2 and the account file is unchanged afterwards. Unverified: an auto pick may differ between the carry and the launch when usage records change in between."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md#Per-task beam settings
    summary: The repository's rule for per-task beam settings still lists the keys without beam.account and says a task's own worktree value applies, which LookupAccount now contradicts for beam.account.
    fix: "In pattern/PATTERN-config-layers.md, section \"## Per-task beam settings\", add `beam.account` to the key list of the Rule line, and add a bullet after \"The value the task's own worktree sets applies.\": \"`beam.account` is the one exception: a task's own worktree files never set it, so `dobbyengine.LookupAccount` skips the task's anchors and the beams above it and the prime decide.\""
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but the diff changes what env.vars CLAUDE_CONFIG_DIR means for a Claude launch and adds a beam.yaml key that an older binary's load refuses; its blast radius \"claude\" leaves out every hub launch and beam config load the change reaches."
    fix: "In _lym/landing/summary.md under ## Merge danger, set the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** hub`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/hold.go:108
    summary: The AccountSwitcher contract still says a session that launched on a directory no account lists records nothing and reports false, but a default launch now records a block and an auto row with an unrecognised record switches and reports true.
    fix: "In internal/shuttleengine/hold.go, replace the line \"A session that launched on a directory no account lists records nothing and reports false.\" with \"A session whose launched account is not recorded records no block.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountverbs_test.go#TestClaude_CarryTranscriptReadsTheRowSetAccountWrote
    summary: The new test duplicates TestClaude_SetAccount/ARegisteredNumberIsWritten, which pins the row set writes, and TestClaude_CarryTranscript in resume_test.go, which pins the carry into the row's account directory.
    fix: "Delete TestClaude_CarryTranscriptReadsTheRowSetAccountWrote from accountverbs_test.go. In TestClaude_CarryTranscript in resume_test.go, seed the row with engine.SetAccount(\"2\") in place of seedRows, logging in accounts 1 and 2 with loginAccounts first, so D10's carry after set keeps its pin."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/claudecli/cli_test.go#TestCommand
    summary: Two added branches have no test row; account set passes a strand name with no slug, such as the prime orch's, and ShowAccounts prints the beam.account does-not-resolve line when Worktree.Account fails.
    fix: "In TestCommand in internal/claudecli/cli_test.go, add a subtest that sets agentname.StrandNameEnv to agentname.Format(\"ly\", \"\", agentname.RoleOrch) and asserts the output does not hold \"for example with `env -C \" (it then fails on the missing hub, past the refusal). In TestClaude_ShowAccounts in accountverbs_test.go, add a subtest whose worktree Account returns an error and assert the second line is \"beam.account does not resolve: <that error>\". Unverified: that agentname.Format accepts an empty slug; read its body before writing the row."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountrow_test.go#TestPrepare_SettlesTheRowAtLaunch
    summary: No row covers a prime or beam whose held auto row is on a registered number with no login, which resolveSetting's auto branch refuses naming the directory.
    fix: "Add a row to TestPrepare_SettlesTheRowAtLaunch: kind prime, machine rowTwoAccounts, setting auto, held {auto, 2}, withoutLogin [2], wantErr [\"{dir2}\"]."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/config_test.go#TestLoadConfig
    summary: Two guards are unpinned; checkTaskSetting refuses a non-canonical text number such as 03, and SwitchAccount reports false for an unusable auto row such as one whose account is default.
    fix: "Add a TestLoadConfig row refusing worktree \"account: \\\"03\\\"\\n\" naming \"beam.account\", and a TestClaude_SwitchAccount row with row &accountRow{Value: \"auto\", Account: \"default\"} and launched \"1\" that records the block on 1, leaves the row as seeded and reports false."
  - id: F9
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/template.yaml#gate_hold_factor
    summary: The diff cuts the two spaces before the gate_hold_factor comment to one, an edit no decision asks for.
    fix: "Restore the line to `gate_hold_factor: 1.5  # ...` with two spaces before the `#`, as its sibling lines have."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:24
    summary: The doc says a task worktree resolves its row at its first launch, but the creation pick through PickAccount writes it when the worktree is made, and a launch fills only a worktree with no row.
    fix: "Replace the line with \"A task worktree resolves its row when it is made, or at its first launch when it has none, and keeps it.\""
---

### [BLOCKING] A resume carries the transcript to the pre-launch account

**Location:** `internal/shuttleengine/claudeengine/resume.go#resumeConfigDir`

**Issue:** `Runner.checkResume` (`internal/shuttleengine/run.go:1188`) calls `CarryTranscript` before `launch` calls `engine.Prepare` (`run.go:719`).
`CarryTranscript` copies into `resumeConfigDir`, which now reads the row as it stands (`rowConfigDir`).
`Prepare` then runs `settleRow(rowAtLaunch)`, which rewrites the row in three cases:
a prime or beam whose `beam.account` changed (D6), an `auto` row on a dropped number, and a task worktree with no row yet.
The launch then exports the new account's directory, which does not hold the transcript, so `--resume` finds no session.
Before this diff the launch resolution only read, so the carry and the launch always agreed.
D10 promises that the next launch copies the transcript into the new account's directory, and D6 makes a changed project value routine for an orch session.

### [MEDIUM] PATTERN-config-layers still describes the per-task keys without beam.account

**Location:** `pattern/PATTERN-config-layers.md#Per-task beam settings`

**Issue:** The diff adds `beam.account` to `beamsetting.TaskKeys`, and `LookupAccount` skips a task's own worktree files.
The rule document still lists the six earlier keys, and says the value a task's own worktree sets applies.
`dobbyengine/doc.go` and the `tasksetting.go` header record the exception, but the repository's rule document does not.

### [MEDIUM] The merge-danger call understates the change

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The door is called `two-way`.
The diff changes what a config setting means: an `env.vars` `CLAUDE_CONFIG_DIR` no longer reaches a Claude launch.
It also adds `account` to `beam.yaml`'s template.
A prime's or beam's committed `beam.yaml` that sets it is refused by an older binary's load, since PATTERN-config-layers says the load refuses a key the template lacks.
A revert therefore needs the operator to unset the key in each such file.
The blast radius `claude` also leaves out the rest: every prime and beam launch now resolves `beam.account` through `hubgeom`, so a failed read refuses the orch's launch, and `beam.yaml` loads hub-wide take the new key.

### [LOW] hold.go's SwitchAccount contract is stale

**Location:** `internal/shuttleengine/hold.go:108`

**Issue:** The diff edits the lines above it but leaves "A session that launched on a directory no account lists records nothing and reports false."
Now a `default` launch records a block.
A run whose record is of no known form switches an `auto` row and reports true, which `ARecordedAccountOfNoKnownFormBlocksNothingAndAnAutoRowSwitchesFromItsOwnAccount` pins.

### [LOW] TestClaude_CarryTranscriptReadsTheRowSetAccountWrote duplicates existing coverage

**Location:** `internal/shuttleengine/claudeengine/accountverbs_test.go#TestClaude_CarryTranscriptReadsTheRowSetAccountWrote`

**Issue:** `TestClaude_SetAccount/ARegisteredNumberIsWritten` pins the row that `set` writes.
`TestClaude_CarryTranscript` in `resume_test.go` pins the carry into the directory of the row's account.
The new test checks only the two together.

### [LOW] Two added branches have no test row

**Location:** `internal/claudecli/cli_test.go#TestCommand`

**Issue:** `refuseRunSession` lets a strand with no slug through, which is what lets the prime's orch run `set`, and no row reaches that branch.
`ShowAccounts` prints a does-not-resolve line when `Worktree.Account` fails, and no row reaches that either.

### [LOW] The prime's auto row on an unlogged registered number is unpinned

**Location:** `internal/shuttleengine/claudeengine/accountrow_test.go#TestPrepare_SettlesTheRowAtLaunch`

**Issue:** `resolveSetting`'s `auto` branch keeps a held `auto` row and checks its login.
A prime or beam on such a row is refused, naming the directory, and no row pins that.
The task-kind no-login row goes through `checkHeldRow` instead.

### [NIT] Non-canonical text numbers and unusable auto rows are unpinned

**Location:** `internal/dobbyengine/config_test.go#TestLoadConfig`

**Issue:** No row reaches `checkTaskSetting`'s `strconv.Itoa(number) == typed` guard with text such as `"03"`.
No row reaches `SwitchAccount`'s `!row.usable()` guard with an `auto` row whose account is not a number.

### [NIT] An unrelated whitespace edit in template.yaml

**Location:** `internal/dobbyengine/template.yaml#gate_hold_factor`

**Issue:** The `gate_hold_factor` line loses one of the two spaces before its comment.
No decision asks for that.

### [NIT] The reference doc misplaces when a task's row is written

**Location:** `docs/reference/claude-accounts.md:24`

**Issue:** `PickWorktreeAccount` → `PickAccount` → `settleRow(rowFresh)` writes the row when batten or adopt makes the worktree.
The launch fill covers only a worktree with no row.

## Rejected

- `DropAccount` has no production caller, so PATTERN-test-only-code's guard reads it as unreachable: the background lets a part add a function that a later part calls, and the Exports line hands the call to account-at-worktree-create.
- The lack of a production caller is likewise no scope gap for the row removal at teardown, which D5 asks for: the Delivers line gives this part only the account-file and launch side.
