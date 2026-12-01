---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/transcriptread.go#addAccountConfigDirs
    summary: "The Goal's D4 point asks the transcript search to cover the account.json config_dir of a session launched before this change, and the diff does not build it, so a pre-deploy session on a named account's directory such as ~/.claude-work is no longer found by CarryTranscript, CheckResume, the live readers or LocateSessions."
    fix: "In internal/shuttleengine/claudeengine/transcriptread.go addAccountConfigDirs, also hand add the directory of every session launched before this change. The engine holds no run-directory root (the Claude struct in claudeengine.go has no run_dir field, and knownConfigDirs gets no run directory), so the account.json files are out of its reach as the code stands. Before this change a launch's account.json config_dir was one of the old claude.accounts entries' config_dir, the env module's CLAUDE_CONFIG_DIR or ~/.claude, and the last two are still searched. So read the retired claude.accounts list's config_dir values from the machine layer, which checkAccountLayers in accountconfig.go already unmarshals: expand a leading ~/ against home, and add each one in addAccountConfigDirs. Leave the launch's own reading of the retired keys as absent unchanged. Add a TestLocateSessions row in transcriptread_test.go with a machine file holding `accounts: [{name: work, config_dir: HOME/.claude-work, weight: 1}]` beside `registered_accounts: {1: {}}` and a session written under HOME/.claude-work, and want that session found. Then drop the change description's design bullet \"The transcript search does not read account.json\" from _lym/landing/summary.md, or reword it to the new behaviour. Unverified: whether the darn-side reader of a run directory could hand account.json to the engine instead; that path was not read."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/runprofile/runprofile.go#AccountSettingKey
    summary: "The beam key account is declared in runprofile rather than in beamsetting, whose package doc says every package takes a beam key's name from there. The account values default and auto are each declared twice, as boardengine.AccountDefault/AccountAuto and as claudeengine's defaultAccountName/autoAccountName. Both break PATTERN-code-conventions' named-constants rule, one named constant declared once and referenced everywhere."
    fix: "In internal/beamsetting/beamsetting.go, which imports nothing, declare AccountKey = \"account\", AccountDefault = \"default\" and AccountAuto = \"auto\", each with a doc comment. Leave TaskKeys unchanged, since account is no beam.yaml key yet. In internal/runprofile/runprofile.go, delete AccountSettingKey and use beamsetting.AccountKey in RefuseAccountSetting; runprofile already imports beamsetting. In internal/boardengine/task.go, delete the AccountDefault/AccountAuto const block and use beamsetting.AccountDefault and beamsetting.AccountAuto in CheckAccount and the Account field's comment, adding the import. Change internal/boardcli/runsettings.go accountText's references from boardengine.AccountDefault/AccountAuto to the beamsetting names. In internal/shuttleengine/claudeengine/accountconfig.go, delete defaultAccountName and autoAccountName and use beamsetting.AccountDefault and beamsetting.AccountAuto at every use (accountenv.go, accountverbs.go and the tests that name defaultAccountName). Unverified: that no import cycle arises from claudeengine or boardengine importing beamsetting; beamsetting.go shows no import block."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardcli/cli.go#storeVerbs
    summary: "An unrequested edit to the upsert Long help cuts beam.autonomy, beam.window_placement and beam.plan_ahead from the per-task run_settings keys, which beamsetting.TaskKeys still lists, so the help is now wrong."
    fix: "In internal/boardcli/cli.go, in storeVerbs' upsertCmd Long text under the \"run_settings\" field, replace the line `per task: beam.pull_request, beam.land_notice, beam.run_watch` with the base text's two lines: `beam.pull_request, beam.land_notice, beam.autonomy, beam.run_watch,` and `beam.window_placement and beam.plan_ahead are per task`, at the same indentation as the line it replaces."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountenv.go#statusLineAccount
    summary: "A session the env module points at a directory that is neither ~/.claude nor a registered number's directory runs `claude statusline 'default'`. Its usage reading then overwrites usage/default.json and its line shows default:, though the added entry records a reading as default's only for a session on default."
    fix: "Two choices. (a) Accept it: keep the code, and reword the change description's bullet \"A session on an unregistered directory\" in _lym/landing/summary.md to say that this session's reading overwrites default's. (b) Build a non-recording form: have statusLineAccount return a reserved label for a launched record whose Account is empty, and have RecordStatusLine show that label's line without calling writeUsage. Then change the AnEnvModuleDirectoryNoAccountNamesShowsDefault row in accountenv_test.go to want that label."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardengine/owners.go#EntryOwnedElsewhere
    summary: "Two of EntryOwnedElsewhere's owner sources have no test row: a stored entry whose owner is another machine, and a new entry whose payload names a project owned elsewhere. stepAccount drives only the prime-owner path."
    fix: "Add a tier-0 table test TestBoard_EntryOwnedElsewhere to a boardengine test file. Seed a board through NewStore, UpsertTask and Save with a task \"held\" whose owner_machine is \"elsewhere-machine\" and a project \"proj\" whose owner_machine is \"elsewhere-machine\", then judge from here = machinename.Identity{Name: \"neve\"}. Want rows: slug held → true; new slug \"fresh\" with project \"proj\" → true; new slug \"fresh\" with no project and an empty prime owner → false. ReadsAsHere in registry.go compares the name with an empty registry. Unverified: whether UpsertTask accepts owner_machine on a project and a task directly; if it refuses, seed through a board file as account_test.go's seedBoardFile does."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardcli/account_test.go#stepAccount
    summary: "accountText's refusals of a non-whole JSON number and of a value that is neither text nor a number have no test row."
    fix: "In internal/boardcli/account_test.go stepAccount, add two upsert-only rows beside the refusals table, each run through runJSON(t, 1, \"upsert\", fmt.Sprintf(task, value)): value `1.5` wanting the error to hold \"1.5\" and \"positive account number\", and value `true` wanting \"account must be text or a number\". Also want no stored task, as the existing rows do."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig
    summary: "No test runs the way forward that CheckAccountNumber and the template name, `lym config claude --layer machine --set 'registered_accounts.<n>={}'`, which adds a new keyed entry to the shaped open map."
    fix: "In internal/shuttleengine/claudeengine/config_test.go TestLoadConfig, in the retired-keys subtest after its existing configengine.Set step, run configengine.Set with pairs []yamlengine.KV{{Key: \"registered_accounts.3\", Value: \"{}\"}} on configengine.LayerMachine. Then want LoadConfig().RegisteredAccounts to hold key \"3\" with a zero RegisteredAccount. Unverified: that yamlengine's set parses `{}` into an entry of the shaped open map; if it refuses, the way forward in CheckAccountNumber (accountverbs.go) and in template.yaml must change to a form the set accepts."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:89
    summary: "The Merge danger blast radius names claude, but the diff can also break board writes (the upsert and promote refusals, the beam-flag refusal in SetOwners) and run seeding, since profiles.yaml no longer loads when any profile holds beam.account."
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line `**Blast radius:** claude` to `**Blast radius:** hub`."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig
    summary: "The once-per-file-and-key-set warning is pinned only for a repeated identical key set. No row checks that the same file warns again once its key set changes."
    fix: "In config_test.go's retired-keys subtest for the row \"the old list alone\", after the second-load check, rewrite the machine file with writeClaudeLayer to hold the old list, account_pins and the registration. Call logs.Reset(), load again, and want the log to hold `lym config claude --layer machine --unset accounts --unset account_pins`. Do it before the Set step, or rewrite the file after it."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengines/shuttleengines_test.go:393
    summary: "The failure messages at lines 393 and 396 still say \"under a listed account\" after the test moved to a registered numbered account."
    fix: "In internal/shuttleengines/shuttleengines_test.go, change \"under a listed account\" to \"under a registered numbered account\" in the t.Fatalf at line 393 and the t.Errorf at line 396."
---

### [BLOCKING] The transcript search skips pre-change sessions' recorded directories

**Location:** internal/shuttleengine/claudeengine/transcriptread.go#addAccountConfigDirs
**Issue:** The Goal's D4 point asks the search to cover "an account.json config_dir of a session launched before this change".
`addAccountConfigDirs` adds only the registered numbers, the worktree entry's number, the env module's directory and `~/.claude`.
A worktree whose entry still names an old account such as `work` gets no directory, because `parseAccountNumber` rejects the name.
So a resume or carry of a session running at deploy time on `~/.claude-work` finds no transcript.
The change description owns the omission as its own design call.
No added entry licenses it, and the description does not call it a parent correction.

### [BLOCKING] Account names and the beam account key are declared more than once

**Location:** internal/runprofile/runprofile.go#AccountSettingKey
**Issue:** `beamsetting.go`'s package doc says every package takes a beam key's name from it, yet `beam.account`'s key lives in runprofile.
`default` and `auto` are declared in boardengine and again in claudeengine, against PATTERN-code-conventions' named-constants rule.

### [MEDIUM] The upsert help drops three per-task run_settings keys

**Location:** internal/boardcli/cli.go#storeVerbs
**Issue:** The help now lists only `beam.pull_request`, `beam.land_notice` and `beam.run_watch` as per-task keys.
`beamsetting.TaskKeys` still includes autonomy, window_placement and plan_ahead, and nothing in the record asks for this edit.

### [LOW] A session on an unregistered directory records its usage as default's

**Location:** internal/shuttleengine/claudeengine/accountenv.go#statusLineAccount
**Issue:** `statusLineAccount` maps an empty Account to `default` whatever the launched directory is.
So another login's readings overwrite `usage/default.json`.

### [LOW] EntryOwnedElsewhere's stored-entry and project-owner paths are untested

**Location:** internal/boardengine/owners.go#EntryOwnedElsewhere
**Issue:** Only the prime-owner path is driven, by stepAccount's other-machine row.

### [LOW] accountText's type and fraction refusals are untested

**Location:** internal/boardcli/account_test.go#stepAccount
**Issue:** The refusal rows cover text and whole numbers only.

### [LOW] The `registered_accounts.<n>={}` way forward is never run

**Location:** internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig
**Issue:** CheckAccountNumber's refusal and the template both name this set, and no test shows that it adds an entry.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:89
**Issue:** Board writes and profile loading change behaviour too, so `claude` understates the reach.

### [NIT] Re-warning after a key-set change is unpinned

**Location:** internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig
**Issue:** The cache key includes the held key set, but only a repeated identical set is tested.

### [NIT] Stale "listed account" wording in a test message

**Location:** internal/shuttleengines/shuttleengines_test.go:393
**Issue:** Two failure messages still use the retired term.

## Rejected

- code-correctness finding 1 (pre-change named accounts lose their transcripts): the same defect as F1, merged into it.
- code-affected-set finding 3 (the beam refusals name `lym config beam --set account=<value>`, which beam.yaml lacks a key for): the Goal's D1 point asks for that exact way forward, so the text follows the answer key.
- code-tests finding 1 (tier-0 boardcli test): the tier is set by the record's acceptance criteria, the writer's own claim, which is no measuring stick with a decision record alone. The Goal names no tier, and stepAccount covers each behaviour.
- code-tests finding 2 (no runlock_test row for account): the diff changes only runlock.go's comment, and scopeChanged's compared fields are unchanged. stepAccount's upsert on a Worktree-Create entry exercises the run-held write.
- code-tests finding 6 (switch from a number no longer registered): it takes the same exclude path that TheExcludedAccountIsNeverTaken and the switch rows pin.
- code-tests finding 8 (the beam flag's run_settings branch is untested): the Goal asks for the branch, and the store cannot reach it today, so no test can drive it.
- code-scope finding 3 (the Manual check section is deleted): it was a one-time check of an earlier landing on named machines, and the switch to numbered accounts made it stale.
