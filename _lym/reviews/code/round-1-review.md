---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/beammodes.go#HubAccounts
    summary: Doc comments of the hub settings table and its account type still say every account registered on this machine, which the filtered overview no longer gives
    fix: "In internal/boardengine/beammodes.go, change the HubAccounts.Accounts field comment (line 89) from \"Accounts holds each registered account.\" to \"Accounts holds each of the hub's registered accounts.\"; in the settingsSection doc (line 275) change \"the accounts registered on this machine\" to \"the hub's accounts registered on this machine\"; in the hubSettingsTable doc (line 339) change \"A row follows for each account registered on this machine.\" to \"A row follows for each of the hub's accounts registered on this machine.\". In internal/hubgeom/beammodes.go, BeamModes doc (line 58), change \"the accounts registered on this machine\" to \"the hub's accounts registered on this machine\"."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:523
    summary: docs/overview.md still describes the README hub settings table and a beam window's account block as every Claude account registered on the machine
    fix: "In docs/overview.md line 523, change \"It also has a row per Claude account registered on the rendering machine,\" to \"It also has a row per Claude account of the hub registered on the rendering machine, only those its claude.account_letters map to while that list is set,\". At line 1857, change \"Below the dobby come the Claude accounts registered on the machine,\" to \"Below the dobby come the hub's Claude accounts registered on the machine,\"."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:208
    summary: The reference doc for lym claude account show omits that an account no hub letter maps to shows as a bare number and says so in place of its admission
    fix: "In docs/reference/claude-accounts.md, after the line \"For each registered account by letter and number it prints its directory, whether it admits a session or why not,\" keep the sentence and add a line before \"Its last line names the account...\": \"An account no hub letter maps to shows by its number alone, such as `[2]`, and says no session of the hub runs on it in place of its admission.\""
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountverbs.go#AccountOverview
    summary: When every listed letter maps to an unregistered number, the overview has no account and no warning, and the only row left gives the false reason that no registered account holds a login
    fix: "In AccountOverview's else branch (len(accounts) > 0), after the next-pick block, add: if letters.listed != nil && len(overview.Accounts) == 0 { overview.Warnings = append(overview.Warnings, \"no registered account is the hub's: \"+letters.hubLettersText(accounts)) }. hubLettersText is a letterMap method in the same package (accountletters.go). Add a row to TestClaude_AccountOverview with list \"[C]\" over registeredOneTwo whose want holds no Accounts and that literal warning, \"no registered account is the hub's: the hub's letters map to C on 3; the registered numbers are 1, 2\", plus the Next and NextReason the row produces; the row's NextReason literal is unverified."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names claudeengine, but a wrong filter breaks the board README's hub settings table, a beam window and lym beam status outside that module"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change \"**Blast radius:** claudeengine\" to \"**Blast radius:** accounts\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountverbs_test.go:452
    summary: The new subtest AnAccountNoListedLetterMapsToIsMarkedAsNotTheHubs is a narrow test the existing subtest AWorktreeWithNoRowAndNoSettingShowsNoRow could hold as a row
    fix: "In TestClaude_ShowAccounts, merge AWorktreeWithNoRowAndNoSettingShowsNoRow and AnAccountNoListedLetterMapsToIsMarkedAsNotTheHubs into one table-driven subtest with fields name, list and want: the first row has list empty and the existing want, the second has list \"[A]\" and the new subtest's want; call listHubLetters only when list is non-empty, as TestClaude_AccountOverview does. Keep both want literals unchanged."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/accountletters_test.go#lettersEngine
    summary: The new helper listHubLetters repeats the account_letters template write that lettersEngine already does inline
    fix: "In lettersEngine (accountletters_test.go), replace the inline writeClaudeLayer(... strings.Replace(ConfigTemplate(), ...)) call with listHubLetters(t, engine, list), keeping the if list != \"\" guard; unverified that engine.dirs.Board equals the board directory engineWithAccounts returns, so check that before the change and leave lettersEngine as it is if they differ."
---

The diff does what the amended entry asks.
With a non-empty `claude.account_letters`, `AccountOverview` drops every registered account no listed letter maps to, so the board README's hub settings table no longer shows `[2]`.
With an empty list, every registered account still shows.
`lym claude account show` still lists every registered account, adds a letter-map line, and replaces an unlinked account's admission with a marker.
The next-pick row is unchanged, since `hubCandidates` already filtered to the hub's accounts.
No consumer of the overview needed the full registered set: the no-registration warning keys off `accounts`, not `overview.Accounts`.
The Root-Cause trailer names the defect the diff removes.

### [MEDIUM] Stale doc comments on the README's account rows

**Location:** internal/boardengine/beammodes.go#HubAccounts
**Issue:** `HubAccounts.Accounts` (line 89), the `settingsSection` doc (line 275), the `hubSettingsTable` doc (line 339) and the `BeamModes` doc in `internal/hubgeom/beammodes.go:58` still describe the accounts as every account registered on this machine.
The diff updated the neighbouring `accountRows` and `ReadAccountOverview` docs but left these.

### [MEDIUM] docs/overview.md still describes every registered account

**Location:** docs/overview.md:523
**Issue:** Line 523 says the README hub table has "a row per Claude account registered on the rendering machine", and line 1857 says the beam window shows "the Claude accounts registered on the machine".
Both now hold only the hub's accounts while `claude.account_letters` is set.

### [LOW] Reference doc omits the unlinked-account marker in show

**Location:** docs/reference/claude-accounts.md:208
**Issue:** The entry asks that show make plain which accounts are not the hub's.
The help text (`internal/claudecli/cli.go`) describes the `[2]` marker, but the reference doc still says each account prints "whether it admits a session or why not".

### [LOW] Empty overview with a misleading next-pick reason

**Location:** internal/shuttleengine/claudeengine/accountverbs.go#AccountOverview
**Issue:** If every listed letter maps to an account number this machine does not register, `overview.Accounts` is empty and no warning is set.
`nextAutoPick` then returns "no registered account holds a login" (`accountpick.go:76`), which is false when the registered accounts are logged in.
That reason is older than this diff, but before it the registered accounts showed beside it.
Now it is the only account line the README and the beam window show.

### [LOW] Blast radius names less than the diff can break

**Location:** _lym/landing/summary.md
**Issue:** The summary says the overview feeds the README's hub settings table, a beam's window and `lym beam status`.
A wrong filter breaks all three, in `boardengine`, `battencli` and `beamcli`, as well as `show`, but the blast radius names only `claudeengine`.
The two-way door holds: no record format, config meaning or outward push changes.

### [LOW] Narrow show subtest could be a row

**Location:** internal/shuttleengine/claudeengine/accountverbs_test.go:452
**Issue:** The new subtest's setup is the same as `AWorktreeWithNoRowAndNoSettingShowsNoRow` except for `listHubLetters(t, engine, "[A]")`, and it compares the same whole-output literal shape.
The diff already used a `list` field for the overview test.

### [NIT] Duplicate template-write helper

**Location:** internal/shuttleengine/claudeengine/accountletters_test.go#lettersEngine
**Issue:** `listHubLetters` and `lettersEngine` each write the same `account_letters` replacement into the hub's claude layer.

## Rejected

- code-scope's LOW scope finding that the filter also narrows the beam window and `lym beam status`: those blocks are read for one hub through that hub's config and are hub views by the same reasoning the entry gives for the README. Filtering only the README mapping would make the hub's views disagree. The change description declares the effect, and it contradicts no goal point.
