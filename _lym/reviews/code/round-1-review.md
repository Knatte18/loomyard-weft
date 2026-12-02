---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount
    summary: register links the shared entries only into a directory it has just created, so an existing ~/.claude-account<n> never gets its absent settings.json, plugins or CLAUDE.md, while the goal asks for linking only absent shared entries
    fix: "In RegisterAccount, keep the refusal of a directory resolving to ~/.claude and the os.Mkdir(dir, 0o700) of an absent directory. Then, for a new and an existing directory alike, link each entry of sharedAccountEntries that ~/.claude holds and that is absent from the account directory: os.Lstat on filepath.Join(dir, name) reports fs.ErrNotExist. Never replace an entry that is there. Split makeAccountDir into the mkdir and a linkSharedEntries(dir, defaultDir string) error helper in the same file. Update RegisterAccount's doc comment, which now says a directory that exists is left as it is. In accountregistry_test.go, change the row RegisterAddsTheNumberAndLeavesAnExistingDirectoryUntouched: rename it, want wantEntries {\"keep.txt\", \"settings.json\"} and wantLinks {\"settings.json\": \".claude/settings.json\"}, and pre-create a regular CLAUDE.md in .claude-account2 that must stay a regular file. Update the register text in docs/reference/claude-accounts.md (the register bullet and step 1 of Wiring a second account), the Long text of accountRegisterCmd in internal/claudecli/machine.go, the RegisterAccount lines of internal/shuttleengine/claudeengine/doc.go, and the Design decisions bullet in _lym/landing/summary.md that says register links only when it creates the directory."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountregistry.go#makeAccountDir
    summary: a link that fails after os.Mkdir returns with the account directory left created, partly linked and unregistered, and a later register finds it present and registers it without the missing links
    fix: "In makeAccountDir, when any fslink.CreateDirLink or CreateFileLink call fails after the os.Mkdir succeeded, remove the directory it created with os.RemoveAll(dir) before returning. Return the link error, and end it with a way forward such as \"; way forward: fix the cause and run lym claude account register <n> again\". That way a failed register leaves no half-made directory. Unverified: whether lym claude account register must work on native Windows, where fslink.CreateFileLink always refuses a file link, so settings.json and CLAUDE.md would fail every time. If it must, that needs its own decision, since this fix only makes the failure clean."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/claudecli/machine.go#runCmd
    summary: "the new refusal \"run takes at most one account before --, got N\" names no way forward, though the record's constraints ask every new refusal to name one"
    fix: "In runCmd's Args function, end the error with a way forward: fmt.Errorf(\"run takes at most one account before --, got %d; way forward: name one account before --, as in `lym claude run 2 -- --continue`\", len(before)). The RunTakesAtMostOneAccountBeforeTheDashes row in internal/claudecli/cli_test.go checks that its wantMessage is contained in the refusal, so it keeps passing."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountregistry.go#registeredNumbers
    summary: a registry file that fails to decode makes every launch, pick, set and status line in every hub refuse with an error that names neither the file nor a way forward
    fix: "In registeredNumbers, return fmt.Errorf(\"claudeengine: read the Claude account registry %s: %w; way forward: fix or remove that file, and the next read seeds it again from the account directories\", path, err) in place of the current read error."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount
    summary: when ~/.claude-account<n> exists but is not a directory (a regular file or a dangling link), register still registers n, though the seed skips such an entry and it can hold no login
    fix: "In RegisterAccount, when os.Lstat finds the path, os.Stat it. Refuse unless it resolves to a directory, with fmt.Errorf(\"claudeengine: account %d's path %s is no directory; way forward: remove or rename it, or register another number\", number, dir). Do this before updateRegistry. This matches the IsDir check seedNumbers applies."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountswitch.go#SwitchAccount
    summary: a usage limit hit by a run launched on default still writes BlockedUntil into usage/default.json, a record that now reads as none and that no reader opens, and the package doc now says usage records are one per account number
    fix: "In SwitchAccount, skip the recordBlocked call when launched.Account is beamsetting.AccountDefault (add the beamsetting import if accountswitch.go lacks it). Update its doc comment to say a run on default records no block. In internal/shuttleengine/claudeengine/accountswitch_test.go, rename the row ADefaultRowRecordsTheBlockOnTheDefaultAccountAndReportsFalse and change its check to require that usage/default.json holds no BlockedUntil, keeping the row assertion. Unverified: that the changed row fails once the skip is removed."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountmigrate.go#numberedRetiredAccounts
    summary: the migration of the retired list registers a ~/.claude-account<n> that resolves to ~/.claude, a number register refuses and the seed skips
    fix: "In numberedRetiredAccounts, compute defaultDir := canonicalConfigDir(filepath.Join(home, claudeConfigDirName)) once. Skip an entry whose expanded dir has canonicalConfigDir(dir) == defaultDir, as seedNumbers does. Add a row to TestClaude_MigratesTheRetiredAccounts whose list names a directory linked to the engine's .claude, and want that number left unregistered."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/accountkeeper.go:14
    summary: four doc comments outside the diff's hunks still say the hub registers accounts, though the diff moves registration to the machine-wide registry and rewrites that wording everywhere else
    fix: "Reword each: internal/shuttleengine/accountkeeper.go:14 to \"such as an account this machine does not register\"; internal/shuttleengine/claudeengine/doc.go:91 to \"while the row says `auto` and the machine registers it\"; internal/battencli/accountpick.go:38 to \"a number this machine does not register\"; internal/boardcli/doc.go:45 to \"a number the machine does not register there is refused\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig
    summary: the retired-key rows take their expected Config from a second LoadConfig call, the code under test, in place of the literal template Config the same test already declares
    fix: "In TestLoadConfig, hoist the literal want Config of the subtest \"an absent base resolves the template\" into a variable templateConfig at the top of the test. Use it in that subtest and in the retired rows' comparison, in place of wantCfg from LoadConfig(configengine.Dirs{Anchor: t.TempDir()})."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:61
    summary: "the blast radius \"accounts\" names less than the diff can break: every told worktree's launch now reads the machine-wide registry before it settles its row, so a registry that does not read refuses every Claude launch in every hub on the machine"
    fix: "Change the line to \"**Blast radius:** shuttle\"."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/claudecli/machine.go#startOperatorSession
    summary: a child ended by a signal makes exitErr.ExitCode() return -1, which becomes the verb's exit code
    fix: "In startOperatorSession, in the errors.As(err, &exitErr) case, return 1 when exitErr.ExitCode() is below 0, and the exit code otherwise."
---

### [MEDIUM] Register never links the shared entries into an existing account directory

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount`

**Issue:** The board entry's goal asks register for "creating a missing directory and linking only absent shared entries", and the tier0 criterion repeats "links only the absent shared entries".
D2's clause "each only when absent, never replacing an entry" only means something if linking also reaches a directory that already exists.
The diff links only inside `makeAccountDir`, which runs only when `os.Lstat` reports the directory absent.
The row `RegisterAddsTheNumberAndLeavesAnExistingDirectoryUntouched` pins the opposite reading, and the change description states it as a design decision.
An operator whose `~/.claude-account2` is already logged in therefore never gets `settings.json`, `plugins` or `CLAUDE.md` linked by register.

### [MEDIUM] A failed link leaves a half-made account directory that a retry registers as is

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go#makeAccountDir`

**Issue:** `makeAccountDir` creates the directory and then returns at the first link error without cleaning up, so the registry is left unchanged and the directory partly linked.
The next `register` finds the directory present, skips `makeAccountDir`, and registers the number with the missing links, and nothing reports them.

### [LOW] The run verb's argument refusal names no way forward

**Location:** `internal/claudecli/machine.go#runCmd`

**Issue:** The record's constraints ask every new refusal to name its way forward; the Args check's error does not.

### [LOW] An undecodable registry refuses every launch without naming the file or a way forward

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go#registeredNumbers`

**Issue:** Every launch, pick, set and status line now reads the registry. A decode failure surfaces as "read the Claude account registry: …", with neither the path nor a way to recover.

### [LOW] Register accepts an account path that is no directory

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount`

**Issue:** `os.Lstat` succeeds on a regular file or a dangling link, so register registers a number whose path can hold no login. The seed skips such an entry because it requires `IsDir`.

### [LOW] SwitchAccount still writes a usage record under default

**Location:** `internal/shuttleengine/claudeengine/accountswitch.go#SwitchAccount`

**Issue:** A usage record naming `default` now reads as none, and no reader opens `usage/default.json`. Yet a usage limit on a default run still writes `BlockedUntil` there.
The package doc now says the usage records are one per account number.

### [LOW] The migration registers a directory that resolves to ~/.claude

**Location:** `internal/shuttleengine/claudeengine/accountmigrate.go#numberedRetiredAccounts`

**Issue:** Register refuses such a number and the seed skips it, but the migration of the retired list adds it.

### [LOW] Doc comments still say the hub registers accounts

**Location:** `internal/shuttleengine/accountkeeper.go:14`

**Issue:** The `PickAccount` doc on `shuttleengine.AccountKeeper` still says "an account the hub does not register". So do `claudeengine/doc.go:91`, `battencli/accountpick.go:38` and `boardcli/doc.go:45`.
The diff rewrites the same wording to "the machine" everywhere else.

### [LOW] The retired-key rows derive their expected Config from the code under test

**Location:** `internal/shuttleengine/claudeengine/config_test.go#TestLoadConfig`

**Issue:** The rows compare a load holding retired keys against a second `LoadConfig` of the template. A fault both loads share cancels out, though the test already declares the template's literal Config.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:61`

**Issue:** `settleRow`, reached from `Prepare` and `OpenLaunch` through `resolveLaunchAccount`, now reads the registry for every told worktree, including one on `default`.
A registry that does not read or seed refuses every Claude launch in every hub on the machine, which is wider than the account verbs.
The door, `one-way`, is right: the diff adds a machine-wide record and retires a config key.

### [NIT] A signal-ended session exits with -1

**Location:** `internal/claudecli/machine.go#startOperatorSession`

**Issue:** `ExitCode()` is -1 for a child a signal ended, and the verb hands that on as its own exit code.

## Rejected

- The code-affected-set lens's finding that the `Loosened-Check: TestConfigModules` trailer names the wrong test: the changed `TestModules_EveryTemplateKeyClassified` still compares the exact key sets, now without the retired key. No assertion was widened or removed, so no trailer is owed.

## Focus departures

None. Every focus entry was driven:
- The registry's seed, lock, lymdirs naming and tolerant read hold.
- The retired key loads as absent with its warning.
- The threshold check is gone, with no dangling reader.
- A `default` row reads as none on every row reader.
- Login skips the login check while run keeps it, and the child is logged and waited on.
- Launchers take each platform's form.
- Machine start adds missing launchers, removes unregistered ones and leaves hub launchers alone.
- The registry reaches its users only through the account capability.
- The docs avoid naming the tooling.
- The Merge danger section was checked.
