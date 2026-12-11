---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/tentaccount.go#revivalTentAccount
    summary: A session opened with lym shuttle open keeps its account in account.json under .lym/shuttle-open/<token>/ and writes no run.json, so its revival and every code run started from it take the fresh-launch account instead of the account the session runs on, while its stored resume line exports its own CLAUDE_CONFIG_DIR, so on an auto worktree the account_dir grant can name another account than the one the revived session reads.
    fix: "In Runner.Open (internal/shuttleengine/open.go), once AddStrand returns, record the strand's GUID and name in the session directory (openSessionDir), written through internal/state as the package's other records are, and change Open's doc comment, which says it writes no run record. In revivalTentAccount and codeRunTentAccount (internal/shuttleengine/tentaccount.go), when the run-dir scan answers ErrNoRunRecord, scan the directories under <anchor>/.lym/shuttle-open/ for that record (by GUID for a revival, by name for a code run) and resolve the account through launchedTentAccount(reader, sessionDir) before falling back to reader.NextTentAccount(). RevivalWrap and CodeRunConfinement already hold the anchor path (paneDir, anchorPath). Add one row each for a revival and a code run of an opened session to TestTentAccount in internal/shuttleengine/tenter_test.go. Unverified: that tenter's policy grants only account_dir and no other account directory, which decides whether the mismatch stops the revived session or only leaves it reading an ungranted directory."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/rundir.go#findRunningRunByStrandName
    summary: The Goal names reaching a code run's session record through the strand's GUID and FindRun; the diff matches LYM_STRAND_NAME against running records instead, newest CreatedAt winning, so a record a crashed driver left at running under a reused role name can hand a later code run a dead run's account, and neither the commit message nor a ruling records the departure.
    fix: "Two choices for the parent. (a) Follow the Goal: resolve the strand name to the live strand's GUID through reed's state of the worktree and look the run up with FindRun (internal/shuttleengine/rundir.go). The decision record's open risk already notes that reading such state from inside a tent is unread. (b) Accept the name lookup as a ruling, and harden it in findRunningRunByStrandName: drop candidates whose StrandGUID is not a live strand in reed's state, so a stale running record is never picked, and add a stale-record row to TestTentAccount."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#declaredAccountDir
    summary: Under a policy that declares account_dir, a session start on an engine with no TentAccountReader refuses, and the way forward tells the operator to start through a session launch, the very start that refused; it also names `lym claude run` from the engine-neutral tenting package.
    fix: "Reword the refusal in declaredAccountDir so its way forward holds for every engine and names no engine's verb, for example: start the session on an engine that keeps accounts, or drop account_dir from the placeholders in <grantsFile> and approve it with <approveLine>. Keep the placeholder's name and the grants file in the text."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/rundir.go#findRunningRunByStrandName
    summary: A run directory with no run.json counts as unreadable, so a code run from a session with no running run refuses, saying to repair a damaged run.json that is only absent, for example a directory caught between its creation and its record's first write.
    fix: In findRunningRunByStrandName count only a record that fails to read (err != nil) as unreadable, and skip a directory whose run.json is absent (!ok) without counting it. Leave findRunByStrand as it is.
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/tentaccount.go#NextTentAccount
    summary: NextTentAccount goes through launchConfigDir, which first takes stale usage readings, sending requests and writing machine-wide usage records, so every code run that falls back to the fresh-launch account (an operator shell, an opened session) now makes those requests from a read of the account, inside the caller's tent when it has one.
    fix: Give launchConfigDir a parameter that skips refreshStaleReadings, or split the row decision out of it into a helper that takes no readings, and have NextTentAccount call that path; keep the refresh on the launch path. Unverified is whether refreshStaleReading's request can reach its host from inside a tent.
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:54
    summary: The package doc's list of the placeholders passed by --set for the placeholders a policy declares names every placeholder but account_dir, which only a later paragraph describes.
    fix: Add account_dir to the placeholder list in internal/shuttleengine/doc.go, as the config directory of the account the start runs on, and keep the later paragraph for how that account is chosen.
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingrestart.go#TentingChanged
    summary: The new engineFor failure is returned bare, naming neither the strand nor a way forward, where every other error of TentingChanged is wrapped with the strand.
    fix: "Wrap the engineFor error in TentingChanged as the function's other errors are, naming the guid, for example fmt.Errorf(\"shuttle: resolve the engine of strand %q for its tenter check: %w\", guid, err)."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:72
    summary: The blast radius names shuttle, but a wrong account resolution refuses every tented code run (gate tiers, drift steps, rename checks), lym claude run and login, and reed, batten and area revivals, which reach well past shuttle.
    fix: "Change the line to `**Blast radius:** tenting`."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shuttleengine/tenter.go:51
    summary: "CodeRunConfinement's doc line \"The code gets that account's variables inside tenter, with those accounts' engine gives every start.\" does not parse."
    fix: "Replace the line with: The code gets that account's variables inside tenter, beside those the accounts' engine gives every start."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/tentaccount.go#NextTentAccount
    summary: NextTentAccount's refusal spells the register verb as a literal, where LaunchedTentAccount beside it uses accountRegisterCommand.
    fix: "Declare a constant for the verb with its placeholder, `lym claude account register <n>`, beside accountRegisterCommand in internal/shuttleengine/claudeengine/accountregistry.go, and use it in NextTentAccount and in the refusal at accountenv.go:254."
---

### [MEDIUM] Opened sessions revive and run code on the fresh-launch account

**Location:** internal/shuttleengine/tentaccount.go#revivalTentAccount

**Issue:** `Runner.Open` writes no `run.json`. Claude's `OpenLaunch` still writes the session's `account.json` into `.lym/shuttle-open/<token>/` (command.go, `writeLaunchedAccount(dir, launched)`), and its stored launch and resume lines export that account's `CLAUDE_CONFIG_DIR` through `account.statement(sh)`.
`revivalTentAccount` scans only the run-dir root and `codeRunTentAccount` only running `run.json` records, so both fall back to `NextTentAccount`.
On an `auto` worktree that pick can differ from the opened session's account.
The revived session then reads one account's directory under a policy whose `account_dir` names another.
D2 says a revival passes the account its run's launched-account record names, and a code run the account lym's record of its session names.
Its fresh-launch fallback is for a strand no shuttle run started, such as a plain shell pane, and an opened session is started by shuttle.
The change description lists this as a design decision; that is the writer's claim, and no ruling settles it.

### [MEDIUM] Code-run lookup by strand name departs from the Goal and can pick a stale record

**Location:** internal/shuttleengine/rundir.go#findRunningRunByStrandName

**Issue:** The Goal says the code run reaches its session's run record through the strand's GUID and `FindRun`.
The diff matches `LYM_STRAND_NAME` among records whose outcome is `running`, newest first.
Reed reuses role names, and a driver that died before `finalize` leaves its record at `running`.
A newer stale record therefore wins over a live session that has no record of its own, and a code run gets a dead run's account.
Only the change description records the departure; the commit message does not name it.

### [LOW] Account refusal points at the start that refused and names a Claude verb

**Location:** internal/tenting/tenting.go#declaredAccountDir

**Issue:** For an engine without `TentAccountReader`, `checkTenterStart` hands `forAgent` a nil resolver.
The resulting refusal tells the operator to start through a session launch or `lym claude run`.

### [LOW] An absent run.json counts as damaged

**Location:** internal/shuttleengine/rundir.go#findRunningRunByStrandName

**Issue:** `if err != nil || !ok { unreadable++ }` turns an absent record into the "repair or remove each damaged run.json" refusal for a code run.

### [LOW] The fresh-launch account read takes usage readings

**Location:** internal/shuttleengine/claudeengine/tentaccount.go#NextTentAccount

**Issue:** `launchConfigDir` calls `refreshStaleReadings` before deciding the row, so a confinement read now sends usage requests and writes usage records.

### [LOW] Package doc's placeholder list omits account_dir

**Location:** internal/shuttleengine/doc.go:54

**Issue:** The list at doc.go:53-59 reads as complete and leaves out the new placeholder.

### [LOW] Bare engineFor error in TentingChanged

**Location:** internal/shuttleengine/tentingrestart.go#TentingChanged

**Issue:** The new early return passes the lookup error through with no strand or way forward.

### [LOW] Blast radius narrower than the diff can break

**Location:** _lym/landing/summary.md:72

**Issue:** The change reaches every tented start: gate code runs, operator launches and revivals all refuse when the account does not resolve.

### [NIT] Garbled doc line on CodeRunConfinement

**Location:** internal/shuttleengine/tenter.go:51

**Issue:** The sentence is missing words and does not parse.

### [NIT] Register verb spelled as a literal

**Location:** internal/shuttleengine/claudeengine/tentaccount.go#NextTentAccount

**Issue:** The verb name now appears as a literal in two refusals, where a named constant should hold it.

## Rejected

- Focus 2, an inherited `CLAUDE_CONFIG_DIR` undoing the account inside tenter: the gate's `confinedEnv` carries only gate-set names (`gateSetEnvNames`), the other `LineWithEnv` callers pass step or holder variables, and the operator launch's `launch.Env` holds the same account's value. No code-run or session path carries an outer `CLAUDE_CONFIG_DIR` onto the env list.
- G3's "by name" read as requiring `NAME="$NAME"` re-export: `CLAUDE_CONFIG_DIR=<dir>` and `env -u CLAUDE_CONFIG_DIR` name the variable explicitly, and the change description gives the reason.
- Focus 6, the new `engineFor` failure in `TentingChanged` as unintended: the restart that follows needs the same engine, so failing the check early is sound; only its message is kept (F7).
- Focus 3, `LaunchedTentAccount` coverage: numbered, legacy `default`, area and unregistered values resolve or refuse as D2 asks; an empty or named account reads as found=false, which D2's "run names no account" refusal covers. `auto` is never written to `account.json`, since `accountLaunch` records the number.
- Focus 7, test economy: `TestTentAccount` is one broad table over the three kinds of start, with the real resolution in claudeengine's `TestTentAccountReader`; no row duplicates another test, and the assertions use literal expected lines.
- Merge door `two-way`: a stored line with the new `'-u' 'NAME'` words still unwraps under an older `Unwrap`, which skips any quoted word before `'sh' -c`; no record format another binary reads changes.
