---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/claude-accounts.md:130
    summary: "The new Admission, Order and Settings text names claude.pacing keys bare (`horizon`, `rate_span`, `minimum_active_time`, `fallback_cap`, and the list `enabled` … `weights`), against PATTERN-config-key-names, which asks for `<module>.<dotted path>` in a doc."
    fix: "In docs/reference/claude-accounts.md, under the Admission, Order and Settings headings the diff adds, write every key in full. `horizon` becomes `claude.pacing.horizon`, and `rate_span` (twice, including \"A `rate_span` over a day\") becomes `claude.pacing.rate_span`. `minimum_active_time` becomes `claude.pacing.minimum_active_time`, and `fallback_cap` becomes `claude.pacing.fallback_cap`. In the Settings list, write `claude.pacing.enabled`, `claude.pacing.target`, `claude.pacing.rate_span`, `claude.pacing.minimum_active_time`, `claude.pacing.fallback_cap`, `claude.pacing.horizon` and `claude.pacing.weights`. Where the Order list names a factor as a weight key, write it as `claude.pacing.weights.weekly_spend` and `claude.pacing.weights.window_room`. The `lym config claude --set pacing.<key>=<value>` command line stays as it is, since it is command syntax and names no key."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountverbs.go:18
    summary: "The diff declares fiveHourWindow and sevenDayWindow in forecast.go, but accountWindows, statusLineWindowLengths and statusBarWindowLabels still spell \"five_hour\" and \"seven_day\" as literals. Each window name is then declared twice, against PATTERN-code-conventions' one named constant referenced everywhere."
    fix: "In internal/shuttleengine/claudeengine/accountverbs.go, replace the literals \"five_hour\" and \"seven_day\" with the constants fiveHourWindow and sevenDayWindow. Both constants are unexported in forecast.go, in the same package claudeengine. That covers accountWindows (line 18), the keys of statusLineWindowLengths (lines 23–24) and the keys of statusBarWindowLabels (lines 29–30). A grep of the production files finds no other literal of either name."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/claudeengine.go:242
    summary: "Every Prepare and OpenLaunch now writes a reservation through reserveLaunch. The amended entry fixes only the reservation record and its count in the burn, and says \"account-pick-admission writes it\", so the writer is a sibling task's work the answer key does not license here."
    fix: "Remove the call c.reserveLaunch(sessionID, launched.Account, session) at internal/shuttleengine/claudeengine/claudeengine.go:242 and at internal/shuttleengine/claudeengine/command.go:508. Remove the reserveLaunch method from sessionledger.go, since a function only a test calls breaks PATTERN-test-only-code. Keep the reservation type, the Reservations map, openReservations, pruneRecords and the drop in recordLaunch. In sessionledger_test.go's AReservationHoldsUntilItsLaunchsFirstStamp, seed the reservation by writing the ledger with updateCacheRecord(ledgerPath(<the rig's machine dir>), ...) in place of rig.engine.reserveLaunch. Unverified: how the rig names its machine dir. In claudeengine/doc.go, replace \"The ledger also holds a reservation for each session a launch builds, under its launch id,\" with a sentence saying the ledger holds reservations under their launch id. Drop the sentence in _lym/landing/summary.md that says each launch now writes a reservation. Leave the session local in Prepare and OpenLaunch, since resolveLaunchAccount still takes it."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountswitch.go:30
    summary: "The SwitchAccount doc comment still says \"Otherwise it picks the account whose quota would go unused first\", but the diff replaced that pick with the first account of the forecast order."
    fix: "In internal/shuttleengine/claudeengine/accountswitch.go, replace the line \"// Otherwise it picks the account whose quota would go unused first.\" with \"// Otherwise it takes the first unblocked logged-in account of the pick's candidate order for a session of no known kind.\" Leave the lines after it as they are."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:14
    summary: "The operator-facing comment on beam.account still defines auto as \"the account whose quota would go unused first among those the hub's letters map to\", a pick the diff removed."
    fix: "In internal/dobbyengine/template.yaml, in the comment on the account key, replace \"the account whose quota would go unused first among those the hub's letters map to\" with \"the account the forecast pick of claude.pacing ranks first among those the hub's letters map to\". Keep the rest of the comment as it is."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1838
    summary: "docs/overview.md still says beam status prints the dobby section, the orch and the adopt checks (line 904), and \"Below the dobby come the orch lines\" (line 1838). The diff puts the accounts block between them and adds `accounts` to the status envelope."
    fix: "In docs/overview.md line 1838, write \"Below the dobby come the Claude accounts registered on the machine, each by its letters and number with its windows' use, reset, reading age and forecast, an absent window, a stale reading and a block named; below them the orch lines of the worktree's own orch and of every beam below it.\" In line 904's Status description, add before the adopt check items that it then prints the same accounts block the window draws."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamsetting/beamsetting.go:66
    summary: "The AccountAuto doc comment still says the owner machine picks \"the account whose quota would go unused first\", which the diff no longer does."
    fix: "In internal/beamsetting/beamsetting.go, replace the AccountAuto comment with \"// AccountAuto lets the owner machine pick, among the hub's letters, the account its forecast pick ranks first.\""
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch
    summary: "recordLaunch drops the launch's reservation at its first stamp even when that stamp carries no activity. activeLaunches skips an entry whose LastActivity is zero, so the session counts in no burn until it shows activity, and two picks in that gap miss each other."
    fix: "In recordLaunch in internal/shuttleengine/claudeengine/sessionledger.go, replace the unconditional delete(ledger.Reservations, launch) with a delete that runs only when entry.LastActivity is not zero (after the merge with the held entry). The reservation then stays until the launch counts as active, or until it lapses. Update the recordLaunch doc comment and claudeengine/doc.go's \"The launch's first stamp drops the reservation\" to say the first stamp that carries activity drops it. Unverified: whether the rig.record call in sessionledger_test.go's AReservationHoldsUntilItsLaunchsFirstStamp carries an activity stamp. If it does not, give that call one so the test still checks the drop."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountadmit.go:114
    summary: "For a window whose reset has passed, accountUsageOf shows the old reading's use, such as 95% used, beside a forecast that reads the window as fresh at 0%. So the overview, beam status and README rows show a used figure the pick does not judge by."
    fix: "In accountUsageOf in internal/shuttleengine/claudeengine/accountadmit.go, set shownWindow.UsedPercentage = window.used in place of reading.UsedPercentage. window.used is the forecast's own use: the reading's while its reset lies ahead, and 0 once it has passed. Keep ResetsAt and ReadAt from the reading. No existing test fixture reads a passed reset through this path, as far as the tests in the diff show."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/pickorder_test.go:131
    summary: "TestClaude_PickAccount_RecordsThePick takes its expected factor names from pickFactorNames(), which reads the same pickFactors slice the record is built from, so the assertion passes by construction."
    fix: "In TestClaude_PickAccount_RecordsThePick in internal/shuttleengine/claudeengine/pickorder_test.go, replace want := pickFactorNames() with want := []string{\"weekly_spend\", \"window_room\"}."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: internal/beamcli/doc.go:219
    summary: "beam status now reads the account overview, whose read writes the account registry's one-time seed and a usage record's one-time take of the hubs' reading. Yet beamcli's doc.go and the status Long help still say it changes nothing, or that its one write is the watcher probe's directory."
    fix: "In internal/beamcli/doc.go line 219, replace \"// It starts and changes nothing.\" with \"// It starts nothing, and writes only what reading the accounts writes: the account registry's one-time seed and a usage record's one-time take of the hubs' reading.\" In internal/beamcli/cli.go line 368, replace \"It starts and changes nothing; its one write is the empty orch directory its watcher probe creates.\" with \"It starts nothing; it writes only the empty orch directory its watcher probe creates, and what reading the accounts writes: the account registry's one-time seed and a usage record's one-time take of the hubs' reading.\""
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's blast radius names accounts, but the diff changes every Claude launch. Prepare and OpenLaunch now run the forecast pick, and LoadConfig now refuses on an invalid claude.pacing block, which every launch loads. So a fault here breaks session launches, not only the account views."
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line to \"**Blast radius:** launches\"."
---

### [BLOCKING] Config keys named bare in the reference doc

**Location:** `docs/reference/claude-accounts.md`, the Admission, Order and Settings sections the diff adds.
**Issue:** PATTERN-config-key-names asks a doc to name a config key in full, `<module>.<dotted path>`.
The new text writes `horizon`, `rate_span`, `minimum_active_time`, `fallback_cap` and the Settings list `enabled` … `weights` bare.
Only `claude.pacing.target` is written in full.

### [BLOCKING] Window names declared as constants and still repeated as literals

**Location:** `internal/shuttleengine/claudeengine/accountverbs.go:18-30` against `forecast.go:19-22`.
**Issue:** The diff adds `fiveHourWindow` and `sevenDayWindow`, while the three window tables keep the literals `"five_hour"` and `"seven_day"`.
PATTERN-code-conventions asks for one named constant, declared once and referenced everywhere.

### [MEDIUM] The launch path writes reservations, which the entry leaves to account-pick-admission

**Location:** `internal/shuttleengine/claudeengine/claudeengine.go:242`, `command.go:508`, and `reserveLaunch` in `sessionledger.go`.
**Issue:** The amended entry's Delivers line fixes the reservation record and counts open reservations in the burn, then says "account-pick-admission writes it".
Commit e89ae6733 adds that writer on every launch, with no trailer or record entry that licenses it.

### [MEDIUM] SwitchAccount's doc comment describes the removed pick

**Location:** `internal/shuttleengine/claudeengine/accountswitch.go:30`.
**Issue:** It still says the switch picks "the account whose quota would go unused first", while the code now takes the first account of `orderCandidates`.

### [MEDIUM] beam.account's template comment describes the removed pick

**Location:** `internal/dobbyengine/template.yaml:14`.
**Issue:** The operator-facing definition of `auto` names the expiring-quota pick that D9 removes.

### [MEDIUM] docs/overview.md leaves out the accounts block

**Location:** `docs/overview.md:904` and `docs/overview.md:1838`.
**Issue:** Both passages describe the window and beam status as if the orch lines followed the dobby directly, with no accounts section.

### [LOW] AccountAuto's doc comment describes the removed pick

**Location:** `internal/beamsetting/beamsetting.go:66`.
**Issue:** It still says auto takes the account whose quota would go unused first.

### [LOW] A first stamp with no activity drops the reservation before the launch counts as active

**Location:** `recordLaunch` in `internal/shuttleengine/claudeengine/sessionledger.go`.
**Issue:** The delete runs on every first stamp.
`activeLaunches` counts only an entry whose `LastActivity` is set and recent, so a session stamped before any activity sits in neither the reservations nor the active launches.

### [LOW] The views show a passed window's old use beside its fresh forecast

**Location:** `accountUsageOf` in `internal/shuttleengine/claudeengine/accountadmit.go:114`.
**Issue:** `forecastAccount` reads a passed reset as 0% used, while the view copies the reading's percentage.
So a window can read "95% used … forecast 0%".

### [LOW] Tautological factor-name assertion

**Location:** `internal/shuttleengine/claudeengine/pickorder_test.go:131`.
**Issue:** The expected names come from `pickFactorNames()`, the same table the code under test records from.

### [LOW] beam status still claims to change nothing

**Location:** `internal/beamcli/doc.go:219`, `internal/beamcli/cli.go:368`.
**Issue:** `dobbyStatus` now calls `hubgeom.ReadAccountOverview`, and through `AccountOverview` that can write the registry seed (`registeredAccounts`) and a usage record (`takeHubReading` in `machineusage.go`).

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`, `## Merge danger`.
**Issue:** The diff touches every Claude launch: `Prepare` and `OpenLaunch` run the forecast pick, and `LoadConfig` refuses an invalid `claude.pacing` block on every load.
"accounts" names only the account views and the pick.

## Rejected

- code-scope's README rendering finding (`internal/boardengine/beammodes.go:395-416`): D15 asks the README rows to read the machine-wide store, and that store is the account overview. Its facts (block, absent, stale, forecast) are the ones D15 sets for every account view, and the rows already carried that overview's window facts before the diff, so showing the new ones is the licensed row reading its store, not new scope.
- code-correctness's F2, a reservation left open when Prepare fails after writing it: D8's 10-minute lapse exists to bound exactly such an unstamped reservation, so the forecast over-counts for at most the lapse by design. F3 also removes the writer from this diff.
