---
verdict: BLOCKING
findings:
  - id: F12
    severity: BLOCKING
    class: decision
    location: internal/shuttleengine/claudeengine/accountregistry.go#linkSharedEntries
    summary: on native Windows fslink.CreateFileLink always refuses, so register refuses every number whose account directory lacks settings.json or CLAUDE.md while ~/.claude holds it, which is every real install; the round-1 fix that links into existing directories widens this from new directories to existing ones, which registered cleanly before
    fix: "Choose one, then apply it. (a) Keep register working on native Windows: in linkSharedEntries, when runtime.GOOS is \"windows\" and the shared entry is a file (info.IsDir() is false), skip it rather than call fslink.CreateFileLink, and return the skipped names so RegisterAccount can report them; RegisterAccount then returns them to the CLI, and accountRegisterCmd in internal/claudecli/machine.go prints each as a warning naming the way forward (copy or link the file by hand). This changes the shuttleengine.AccountKeeper RegisterAccount signature in internal/shuttleengine/accountkeeper.go and its callers and stand-ins. Update the register text in docs/reference/claude-accounts.md, the Long text of accountRegisterCmd and the RegisterAccount lines of internal/shuttleengine/claudeengine/doc.go to say a file entry is not linked on Windows. (b) Accept that register refuses on native Windows while ~/.claude holds a shared file: leave the code, and state that limit with its way forward (register on Linux, macOS or WSL) in the register bullet of docs/reference/claude-accounts.md, the Long text of accountRegisterCmd and the RegisterAccount doc comment. Either way TestClaude_AccountRegistry keeps its Windows skip. Unverified: whether a directory junction made by fslink.CreateDirLink for plugins is removed by os.RemoveAll without following it on Windows, since no Windows host was available to run it."
prior:
  - id: F1
    status: resolved
    answer: RegisterAccount now calls linkSharedEntries for a new and an existing directory alike, linking only entries os.Lstat reports absent; the row RegisterLinksOnlyTheAbsentSharedEntriesIntoAnExistingDirectory pins it, and the docs, Long text, doc.go and summary say so. The fixer's wantEntries change is correct, since the row pre-creates CLAUDE.md.
  - id: F2
    status: resolved
    answer: a failed link removes a directory the call created with os.RemoveAll and registers nothing, so a retry finds the path absent and runs as a first register; the error names the way forward. The Windows gap the fix named as unverified is raised as F12.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: an existing path is Stat-ed and refused unless it is a directory, a dangling link included, before linkSharedEntries and updateRegistry run; the row RegisterRefusesANumberWhoseAccountPathIsNoDirectory pins that the registry is unchanged.
  - id: F6
    status: resolved
    answer: SwitchAccount skips recordBlocked when the launched account is default, its doc comment says so, and the row ADefaultRowRecordsNoBlockAndReportsFalse checks that default holds no block.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [BLOCKING] Register cannot link a shared file on native Windows

**Location:** internal/shuttleengine/claudeengine/accountregistry.go#linkSharedEntries

**Issue:** `linkSharedEntries` calls `fslink.CreateFileLink` for `settings.json` and `CLAUDE.md`.
On Windows that function refuses unconditionally (`internal/fslink/fslink_windows.go:102`), and the Claude engine does run on native Windows (the `runtime.GOOS == "windows"` branches in `claudeengine.go` and `command.go`, and `desktoplauncher.FormWindows`).
So on a native Windows machine whose `~/.claude` holds either file, `lym claude account register <n>` refuses for every number whose directory lacks it.
Before the round-1 fix, an existing account directory took no links and registered cleanly there.
Now it takes the same refusal, so on Windows the verb succeeds only for a directory that already holds both files.
The refusal's way forward, "fix the cause and run register again", has no cause the operator can fix.
`TestClaude_AccountRegistry` skips on Windows, so nothing catches this.
Round 1's F2 left this as an unverified question for a separate decision.
The decision record asks for linking through `internal/fslink` and does not say what Windows does, so the choice belongs to the parent.

## Rejected

- The cleanup after a failed link removes only a directory the call created, so a retry runs as a first register.
  An existing directory keeps the links already made, and a retry links only the ones still absent. No defect.
- An existing entry is checked with `os.Lstat` before linking, and `fslink`'s `prepareLink` also refuses to overwrite, so no present entry is replaced. No defect.
- A path that exists and is no directory, a dangling link included, is refused before `updateRegistry`. No defect.
- `numberedRetiredAccounts` skips an entry that resolves to the default directory, and the row `ANumberedDirectoryLinkedToTheDefaultDirectoryRegistersNothing` pins it. No defect.
- The docs and comments the focus names agree with register's behaviour.
  `shuttleengine.AccountKeeper`'s RegisterAccount comment ("creates the account's directory when it is absent, sharing the default login's settings with it") does not mention linking into an existing directory.
  The summary's registry bullet says the entries are linked "into the new directory", although its Design decisions bullet covers existing directories.
  Both are LOW wording gaps, and this incremental round raises only BLOCKING findings, so neither is raised.
