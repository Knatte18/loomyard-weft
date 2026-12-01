---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "No fix in this round touched the transcript search: the changes file lists only accountverbs.go, and the fixer gave F1 no disposition. knownConfigDirs and addAccountConfigDirs in transcriptread.go still find a pre-change ~/.claude-work session only through retiredAccountConfigDirs. That route ends once the operator runs the warning's own --unset accounts. The parent ruled the finding in scope, so it is carried as design."
  - id: F2
    status: resolved
    answer: "CheckAccountNumber's way forward now renders `--set '%s.%d={}'` with registeredAccountsKey, and the refusal names the key through keyName(registeredAccountsKey). Outside comments and the yaml struct tags, which cannot take a constant, no Go production file of the package spells registered_accounts by hand."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/accountconfig.go#retiredAccountConfigDirs
    summary: "Take a session launched before the change on a named account's directory, such as ~/.claude-work. CarryTranscript, CheckResume, registryDirs and LocateSessions find it only while the machine file still holds the retired accounts list. The load warning's own way forward, lym config claude --layer machine --unset accounts, removes that list. After the unset, knownConfigDirs (fix site: internal/shuttleengine/claudeengine/transcriptread.go#addAccountConfigDirs) searches only ~/.claude, the registered numbers, the entry's number and the env module's directory. The worktree's old entry holds a name, not a number, so a resume of that session gets ErrNoTranscript. Neither the warning, docs/reference/claude-accounts.md nor the change description's design bullet says so. The Goal asks the search to cover an account.json config_dir of a session launched before this change, a route that does not depend on the retired keys."
    fix: "Build the account.json route the Goal asks for. (1) In internal/shuttleengine/rundir.go (package shuttleengine), export the run-directory root, for example `func RunDirRoot(cfg Config, anchorPath string) string { return runDirRoot(cfg, anchorPath) }`. runDirRoot is unexported today, and FindRun is the only exported wrapper. (2) In internal/shuttleengine/claudeengine/transcriptread.go addAccountConfigDirs, load the shuttle config with shuttleengine.LoadConfig(configengine.Dirs{Anchor: c.dirs.Anchor}, \"shuttle\"). For each directory entry under shuttleengine.RunDirRoot(cfg, c.dirs.Anchor), call readLaunchedAccount(entryPath) and add its ConfigDir when found. Log a read failure at Warn and skip it, as the function does for its other sources. Update the knownConfigDirs and addAccountConfigDirs doc comments to name this source. (3) Add a TestLocateSessions row in transcriptread_test.go whose machine file holds no retired keys and whose run directory under the engine's anchor holds an account.json naming HOME/.claude-work. The row expects that directory's session to be found. (4) In _lym/landing/summary.md, rewrite the design bullet \"The transcript search does not read account.json\" to say the search reads the config_dir of each kept run directory's account.json. Keep or drop the retired-list route as you choose. Facts read: sweepOrphans in rundir.go keeps a stopped run that a later start of its role may resume, so a resumable session's run directory, and its account.json, outlive the run. Unverified: that c.dirs.Anchor is the anchorPath the shuttle Runner passes to runDirRoot for the same worktree. Read how the Runner gets its anchorPath before relying on it."
---

### [BLOCKING] A pre-change named-account session is lost to the transcript search once the operator follows the warning

**Location:** `internal/shuttleengine/claudeengine/accountconfig.go#retiredAccountConfigDirs`, searched from `internal/shuttleengine/claudeengine/transcriptread.go#addAccountConfigDirs`

**Issue:** This settles focus question 1, and the answer is that the session is not found.
`addAccountConfigDirs` adds four sources: the registered numbers' directories, `retiredAccountConfigDirs`, and the number the worktree's entry names through `parseAccountNumber`.
The fourth source, `knownConfigDirs`, adds the env module's `CLAUDE_CONFIG_DIR` and `~/.claude`.
A worktree that ran on `~/.claude-work` before the change has the old name, such as `work`, as its account-file entry, and `parseAccountNumber` rejects it.
So `~/.claude-work` is searched only through the machine file's retired `accounts` list.
`warnRetiredAccountKeys` logs `lym config claude --layer machine --unset accounts` as the way forward, and once that runs, `retiredAccountConfigDirs` returns nothing.
`CarryTranscript`, `CheckResume`, through `registryDirs`, and `LocateSessions` all read `knownConfigDirs`, so a resume of such a session finds no transcript, and its live holder goes unseen.
No other route reaches it.
The transcript readers get no run directory: `Runner.checkResume` calls `CarryTranscript(spec.ResumeSessionID, r.paneCwd)` and `CheckResume` with the same two arguments.
The warning text, the retired-keys paragraph of `docs/reference/claude-accounts.md` and the change description's design bullet all leave the loss unstated.
The Goal asks for the search to cover "an account.json config_dir of a session launched before this change", and the parent ruled this finding in scope.

Focus question 2 is not a defect:
`CheckAccountNumber` names the key through `keyName(registeredAccountsKey)` in the refusal and through `registeredAccountsKey` in the `--set` path.
The module-relative key is the right form for that path.
