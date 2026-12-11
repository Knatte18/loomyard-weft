---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/tenting/readprobe.go#readTargets
    summary: The read probe walks beneath the credential directory with the calling lym's own reach, so inside a closed area, or when lym-credentials is a symlink, no file beneath it is probed and a tent that can read the area token passes all three checks.
    fix: "Two changes. (1) In internal/githubclient/areatoken.go add an exported `AreaTokenFile() string` that returns the package variable `areaTokenFile` (set by `InstallAreaToken`, which cmd/lym/main.go `installAreaSeams` calls for every non-test command inside an area). In internal/shuttleengine/tentcredentials.go give `tentCredentials` an `areaToken string` field set from `githubclient.AreaTokenFile()` in `resolveTentCredentials`, and have `paths()` append it and its directory (`filepath.Dir`) when it is non-empty, so a lym inside an area names the area token paths it cannot reach by listing lym-credentials. (2) In `readTargets`, walk a directory root through its resolved path: call `filepath.EvalSymlinks(root)` and pass the result to `filepath.WalkDir`, mapping each visited path back under `root` with `filepath.Join(root, rel)` so `readableOf` matches the names the probe prints. Add a row to `TestConfinement_CheckProbesReads` whose read path is a symlink to `openDir` and expect the file beneath it in `Readable`. Unverified: whether a session started inside an area always runs in a lym process that went through `installAreaSeams` before `checkStart` (the reed revival path in areacli/inside.go runs in such a process; other paths were not traced)."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/standalonestate/standalonestate.go#UserConfigSibling
    summary: The credential directory, state a confined session must not reach, is placed beside the per-user config directory, while PATTERN-lym-files places such state under the per-user lym state directory; the answer key asks for the config sibling, and the constraint wins.
    fix: "Resolve lym's credential directory under `standalonestate.UserStateDir()` as `filepath.Join(stateDir, lymdirs.CredentialDirName)` instead of beside the config directory: change `githubclient.CredentialDir` (internal/githubclient/credentialdir.go) to build it that way, and delete `UserConfigSibling`, its doc line in internal/standalonestate/doc.go and `TestUserConfigSibling`, since nothing else calls it. Keep the old place (`standalonestate.UserConfigDir()`) and the migration unchanged. Update the paths in docs/slack-app.md, in the doc comments that say `beside lym's per-user config directory` (lymdirs/dirs.go `CredentialDirName`, githubclient/credentialdir.go `CredentialDir`, githubclient/doc.go), in the expected paths of `TestCredentialDir_MovesOldPlaceTokens`, `TestCredentialDir_UnreadableOldPlace`, `TestCacheDirRedirection_HonoursOverride`, `TestSlackMachine` and `TestCheckStart_RefusesATentThatCanReadCredentials` (each sets the state base through `XDG_STATE_HOME` or `LYM_STATE_HOME`, which `tmuxkit.Main` already points at a temp directory), and in _lym/landing/summary.md. State in the commit message that PATTERN-lym-files' Machine-wide state rule overrides the record's placement. Unverified: that no hub policy grants the per-user state directory for reading; the read probe refuses one that does, as it does now."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-correctness
    location: internal/areacli/gitcredential.go#answerGitCredential
    summary: Inside a tent in a closed area the git credential helper still tries to read the area token, against D5's 'reads no token', and its failure names a way forward (write the token file) that does not apply there.
    fix: "In `answerGitCredential`, after the protocol and host test, return nil (answer nothing) when `tenting.Inside()` reports true, before `lymCredentialDir` is called; import internal/tenting in gitcredential.go. Add a row to the area git-credential case of `TestArea` in internal/areacli/area_test.go that runs the helper with `LYM_TENTED=1` and expects no password line. Unverified: that areacli may import internal/tenting under its import rules; areacli/inside.go already reaches shuttleengine, which imports tenting."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/githubclient/transport.go#ErrNoTentRoute
    summary: The tented refusal's way forward names docs/tenter-network.md, which does not exist in this tree; D5 marks it new, and it lives on a sibling branch (commit c9dc0a4cc) that this part does not include.
    fix: "Defer to the run's parent, who chooses: accept that the doc lands with the sibling part that writes it, so the reference dangles only until both land; or add docs/tenter-network.md in this part with a section naming LYM_GITHUB_API_URL and the policy's GitHub API route."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/shuttleengine/tentcredentials_test.go#TestCheckStart_RefusesATentThatCanReadCredentials
    summary: Acceptance criterion 2 asks for a revival through RevivalWrap that refuses and replays nothing; the test drives revivalLine with an injected check seam instead, which the change description names as a departure no ruling records.
    fix: "Defer to the run's parent, who chooses: accept revivalLine as the tested seam, since RevivalWrap only loads the config layers and the account before calling it with `tenterSeams{}`; or build a RevivalWrap-level test, which needs config dirs with the tenting switch on and a real tenter start, so it belongs to a tier that runs tenter."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentcredentials.go#resolveTentCredentials
    summary: Under a relative XDG_CONFIG_HOME or GH_CONFIG_DIR the old-place token paths and gh's hosts file reach Confinement.Check as relative paths, which readTargets resolves against lym's working directory and the probe shell against the check's directory, so a readable file can be judged missing.
    fix: "In `resolveTentCredentials`, pass each old-place path and the gh hosts path through `filepath.Abs` before storing them in `tentCredentials`, returning its error wrapped with the way forward to set the variable to an absolute path; the same absolute paths then feed both `paths()` and `refusal`'s `slices.Contains` match."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/githubclient/credentialdir.go#oldPlaceTokenNames
    summary: An old-place area-token directory that is a symlink is neither moved nor probed, and an old-place token file that is a symlink is moved as a link, leaving its content at the link's target where the probe no longer looks.
    fix: "In `oldPlaceTokenNames`, treat an `area-token-` entry whose `Type()` has `fs.ModeSymlink` like a directory (test the token file beneath it with `os.Lstat`). In `migrateTokenFile`, when `oldInfo.Mode()` is not regular, return an error naming the path instead of renaming, so the migration reports `ErrCredentialMigration` and the old-place path stays listed for the probe."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/githubclient/credentialdir.go#migrateTokenFile
    summary: When the old place and the credential directory are on different filesystems the rename fails with EXDEV on every resolve, and the refusal's old-place way forward (deploy the current lym) cannot clear it.
    fix: "In `migrateTokenFile`, when `os.Rename` fails with an error matching `syscall.EXDEV`, copy the old file into a temp file in `filepath.Dir(newPath)` with mode 0o600, rename the temp file onto `newPath`, then remove `oldPath`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:26
    summary: The change description lists the token cache among callers that log a warning when the migration fails, but cacheDir discards the error without logging.
    fix: "In _lym/landing/summary.md, drop `the token cache, ` from the list of callers that log a warning and continue, and add a sentence that the token cache ignores a failed move and starts afresh in the credential directory."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:85
    summary: The blast radius 'credentials' names less than the diff can break; a failure in resolveTentCredentials refuses every session launch, code run and revival on the machine, and the move also reaches the Slack relay and closed areas.
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** machine`."
---

### [BLOCKING] The read probe misses files beneath the credential directory that the checking lym cannot list

**Location:** internal/tenting/readprobe.go#readTargets

**Issue:** `readTargets` finds what lies beneath a read path by walking it with the reach of the lym making the check.
Inside a closed area that lym can read `lym-credentials/area-token-<key>` (the area's ruleset grants `geom.TokenDir` alone, internal/areaengine/ruleset.go:54), but it cannot list `lym-credentials`.
`filepath.WalkDir` then fails on the root and returns `fs.SkipDir`, so the only read path is the directory itself.
A session tent whose policy grants, say, `~/.config` for reading can read the area token there, because Landlock grants intersect on the token directory.
The probe's `ls -A` of `lym-credentials` fails, and nothing beneath it is probed, so the launch, code-run and revival checks (the revival in areacli/inside.go:273 included) all pass.
D4 asks them to refuse a tent that can read "the new directory or anything under it".
The same gap hits a credential directory that is itself a symlink: `os.Stat` sees a directory, but `WalkDir` takes `Lstat` of the root and does not descend.

### [BLOCKING] The credential directory's placement breaks PATTERN-lym-files

**Location:** internal/standalonestate/standalonestate.go#UserConfigSibling

**Issue:** PATTERN-lym-files' Machine-wide state rule (pattern/PATTERN-lym-files.md:66) reads: "Placing state that is a fact of the machine rather than of one hub, or a worktree's state a confined session must not reach: under the per-user lym state directory, in a directory `lymdirs` names."
The credential directory exists so that no confined session can reach it, but `UserConfigSibling` puts it beside the per-user config directory, at `~/.config/lym-credentials`.
No commit carries a `Pattern-Departure:` trailer, and the background file does not name the directory.
D4 and the board entry ask for the config-directory sibling; the constraint wins over the answer key, as this review's instructions require, so the fix moves the directory.

### [MEDIUM] The area git credential helper reads a token inside a tent

**Location:** internal/areacli/gitcredential.go#answerGitCredential

**Issue:** The helper resolves the credential directory and calls `githubclient.ReadAreaToken` with no test of the tent mark.
Inside a session tent in an area, the start check has made sure the token cannot be read, so the read fails.
The resulting `areaTokenError` tells the operator to write a token into the file, which is the wrong way forward there.
D5 says a marked lym process reads no token.

### [MEDIUM] The tented refusal names a document missing from this tree

**Location:** internal/githubclient/transport.go#ErrNoTentRoute

**Issue:** `ErrNoTentRoute` points at `docs/tenter-network.md`, which `ls` reports absent.
D5 marks it new, and the scope lens found it on another branch (commit c9dc0a4cc).
The board entry's Delivers list for this part does not include it, so which part lands it is the parent's call.

### [MEDIUM] Acceptance criterion 2's revival is not driven through RevivalWrap

**Location:** internal/shuttleengine/tentcredentials_test.go#TestCheckStart_RefusesATentThatCanReadCredentials

**Issue:** The criterion reads "a revival through `RevivalWrap` whose policy's grants reach the new directory refuses and replays nothing".
The revival row calls `revivalLine` with an injected check, and the change description's design decisions name this as the writer's own choice.
The record has no ruling on it.

### [LOW] Relative credential paths reach the probe

**Location:** internal/shuttleengine/tentcredentials.go#resolveTentCredentials

**Issue:** `OldPlaceTokenFiles` builds on `standalonestate.UserConfigDir`, which keeps a relative `XDG_CONFIG_HOME`, and `GHHostsFile` keeps a relative `GH_CONFIG_DIR` or `XDG_CONFIG_HOME`.
The `Check` contract says each read path is absolute.
`readTargets` stats against lym's working directory, while the probe shell runs with `cmd.Dir` set to the check's directory, so the two can disagree about whether a file exists.

### [LOW] Symlinked token files and directories at the old place

**Location:** internal/githubclient/credentialdir.go#oldPlaceTokenNames

**Issue:** For a symlink to a directory, `entry.IsDir()` is false, so an `area-token-<key>` link is skipped.
`migrateTokenFile` takes `Lstat` and renames the link itself, so a linked `credentials.json` or `slack.json` leaves its content at the target, which neither the old-place list nor the non-following walk probes.

### [LOW] A rename across filesystems fails on every resolve

**Location:** internal/githubclient/credentialdir.go#migrateTokenFile

**Issue:** `os.Rename` has no copy fallback.
With `~/.config/lym` on another mount, the move fails each time with EXDEV.
The refusal then names the old-place way forward, deploying the current lym, which cannot clear it.

### [LOW] The change description says the token cache logs a failed move

**Location:** _lym/landing/summary.md:26

**Issue:** `cacheDir` (internal/githubclient/cache.go) calls `dir, _ := CredentialDir()` and drops the error, so it logs nothing.

### [LOW] The blast radius is narrower than what the diff can break

**Location:** _lym/landing/summary.md:85

**Issue:** `checkStart` now resolves and creates the credential directory before every check.
A fault there refuses every session launch, code run and revival on the machine.
The same change moves the Slack token and each area's token, so the Slack relay and closed areas are also exposed.
One word that covers all of that is `machine`.

## Rejected

- code-affected-set N1, the `"/c/lym"` argument in areaengine/file_test.go:123: the row tests a path join against a literal, and the argument is an opaque string whose name does not change what the test checks.
- code-correctness, a file name holding a newline missed by `readableOf`: lym names the credential paths itself, and only a writer to the credential directory, which no tent is, could make such a name; the lens accepted it too.
- code-scope reported no findings; its trace agrees with the kept findings above.
