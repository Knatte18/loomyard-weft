---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    location: internal/shuttleengine/claudeengine/accountconfig.go#retiredAccountConfigDirs
    summary: "Sessions launched before this change on a named account's directory, such as ~/.claude-work, are found only while the machine file still holds the retired accounts list. The load warning's own way forward, lym config claude --layer machine --unset accounts, removes that list. After the operator runs it, CarryTranscript, CheckResume, the live readers and LocateSessions no longer search ~/.claude-work, so resuming such a session (an orch that ran on an old pin, for example) finds no transcript. The Goal's D4 point asks for the account.json config_dir of such a session, and that route does not depend on the operator keeping the retired keys."
    fix: "Two choices. (a) Accept the gap: in internal/shuttleengine/claudeengine/accountconfig.go warnRetiredAccountKeys, when held contains retiredAccountsKey, add a sentence to the logged warning saying that once accounts is unset, transcripts of sessions launched before the change under its config_dir values are no longer searched, so resume those sessions or move their projects/ directories into ~/.claude or a registered ~/.claude-account<n> first. Say the same in docs/reference/claude-accounts.md, in the paragraph on the retired keys, and in the change description's design bullet \"The transcript search does not read account.json\" in _lym/landing/summary.md. (b) Build the account.json route: have knownConfigDirs in transcriptread.go also add the config_dir of every account.json under the hub's shuttle run directories, read through shuttleengine.LoadConfig(c.dirs, \"shuttle\").RunDir, and add a TestLocateSessions row whose machine file holds no retired keys and whose run directory's account.json names HOME/.claude-work. Unverified for (b): the layout of run directories under shuttle.run_dir, and whether a run directory outlives its run long enough for a later resume to read it; neither was read."
  - id: F2
    severity: BLOCKING
    class: consistency
    location: internal/shuttleengine/claudeengine/accountverbs.go#CheckAccountNumber
    summary: "CheckAccountNumber's refusal writes the key name as the literal 'registered_accounts.%d={}' in its way forward, while the same package declares it once as registeredAccountsKey. That breaks PATTERN-code-conventions' named-constants rule: a key name that can go stale must be one named constant, referenced everywhere."
    fix: "In internal/shuttleengine/claudeengine/accountverbs.go CheckAccountNumber, change the format text `--set 'registered_accounts.%d={}'` to `--set '%s.%d={}'`. Change the final arguments from `number, number)` to `number, registeredAccountsKey, number)`. registeredAccountsKey is the unexported const in accountconfig.go of the same package claudeengine. The boardcli step stepAccount wants the text \"registered_accounts\" in this refusal, and the refusal still holds it through keyName and the rendered --set, so the test stays as it is."
prior:
  - id: F1
    status: resolved
    answer: "addAccountConfigDirs now adds retiredAccountConfigDirs' values with ~/ expanded, and TestLocateSessions has rows for an absolute and a ~/ config_dir. The gap left once the retired list is unset is raised as the new F1."
  - id: F2
    status: resolved
    answer: "beamsetting declares AccountKey, AccountDefault and AccountAuto once. runprofile, boardengine, boardcli and claudeengine reference them, and the duplicate declarations are gone. The touched packages build, and beamsetting imports nothing, so no cycle arises."
  - id: F3
    status: resolved
    answer: "The upsert Long help lists beam.pull_request, beam.land_notice, beam.autonomy, beam.run_watch, beam.window_placement and beam.plan_ahead, exactly beamsetting.TaskKeys."
  - id: F4
    status: resolved
    answer: "The code gives every session the status line, as the added entry 'Every session shows the account line' asks. The change description's bullet 'A session on an unregistered directory' states that such a session's reading is recorded as default's, which is choice (a). No pick or report reads usage/default.json."
  - id: F5
    status: resolved
    answer: "TestBoard_EntryOwnedElsewhere covers a held entry under a project owned elsewhere, a new entry naming that project, and a new entry with no project and no prime owner. The fixer's seeding through board.json is sound, since a task takes its effective owner from its project."
  - id: F6
    status: resolved
    answer: "stepAccount's typeRefusals rows cover 1.5 and true, each wanting nothing stored."
  - id: F7
    status: resolved
    answer: "The retired-keys subtest sets registered_accounts.3={} on the machine layer and wants account 3 loaded at its zero value."
  - id: F8
    status: resolved
    answer: "The change description's Merge danger reads **Blast radius:** hub."
  - id: F9
    status: resolved
    answer: "The 'old list alone' row rewrites the file with the pins added and wants a new warning naming both --unset flags."
  - id: F10
    status: resolved
    answer: "Both messages now say 'under a registered numbered account'."
---

### [BLOCKING] Following the retired-key warning drops the search for pre-change sessions

**Location:** `internal/shuttleengine/claudeengine/accountconfig.go#retiredAccountConfigDirs`

**Issue:** The focus asked whether a session launched before this change on a directory such as `~/.claude-work` is still found.
It is, through `addAccountConfigDirs` (transcriptread.go), which adds the `config_dir` of each entry of the machine file's retired `accounts` list, but only while that list stays in the file.
`warnRetiredAccountKeys` tells the operator to run `lym config claude --layer machine --unset accounts`.
Once they do, `knownConfigDirs` no longer names `~/.claude-work`.
`CarryTranscript` and `CheckResume` (resume.go) and `LocateSessions` then find no copy of such a session.
`checkResume` in `internal/shuttleengine/run.go` refuses the resume when the transcript is nowhere.
The Goal's D4 point names the `account.json` `config_dir` of such a session, a record that does not disappear when the operator follows lym's own warning.
`Runner.checkResume` hands the engine only the pane cwd, and the `Claude` struct holds no run-directory root, so the `account.json` route needs plumbing this diff does not have.
That makes it a choice between accepting the gap with a warning that says so and building the route.

### [BLOCKING] Key name repeated as a literal in CheckAccountNumber's way forward

**Location:** `internal/shuttleengine/claudeengine/accountverbs.go#CheckAccountNumber`

**Issue:** The refusal's format string spells `registered_accounts.%d={}` by hand.
The same statement already names the key through `keyName(registeredAccountsKey)`, and `accountconfig.go` declares `registeredAccountsKey` as the one constant.
A rename of the key would leave this way forward naming a key that no longer exists.
Round 2 rewrote this statement's argument line for F2.

## Rejected

- Focus: the upsert Long help's per-task `run_settings` keys match `beamsetting.TaskKeys`, so this is not a defect.
- Focus: `beam.account`, `default` and `auto` are each one constant in `beamsetting`. `go build` of beamsetting, boardengine, boardcli, claudeengine, runprofile, configreg and shuttleengines succeeds, and beamsetting imports nothing, so no import cycle arises.
- The quoted `"default", "auto"` in the promote flag help and the upsert Long help are user-facing help prose, not use-site identifiers, so they are not flagged under the named-constants rule.
- `checkProjectFields` points a beam project at `lym config beam --set account=<value>`, though the beam template holds no `account` key yet. The Goal's D1 asks for this text verbatim, so it is no finding against the diff.
