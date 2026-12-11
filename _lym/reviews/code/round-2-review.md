---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: internal/githubclient/credentialdir.go#oldPlaceTokenNames
    summary: Inside a closed area lym's config directory cannot be listed, since the area grants only {lym_config}/machine.json there, so OldPlaceTokenFiles fails and resolveTentCredentials (internal/shuttleengine/tentcredentials.go) refuses every tented launch, code run and revival in the area before the area token probe F1 added is reached, naming a way forward (make the directory readable) that does not apply.
    fix: "In internal/githubclient/credentialdir.go `oldPlaceTokenNames`, when `os.ReadDir(oldDir)` fails with an error matching `fs.ErrPermission`, return the two fixed names `credentialFileName` and `lymdirs.SlackTokenFileName` with a nil error instead of the error, so the tent check probes them by name (the probe script prints a read path only when it exists and opens, see `probeScript` in internal/tenting/tenting.go). In `migrateCredentials`, when that first listing fails with `fs.ErrPermission`, return nil before `os.MkdirAll`: a process that cannot list the old place can move nothing from it, and logging ErrCredentialMigration on every resolve inside an area (hubgeom.SlackMachine, areacli's lymCredentialDir, cmd/lym installAreaSeams, resolveTentCredentials) is noise. Update the doc comments of `oldPlaceTokenNames`, `OldPlaceTokenFiles` and `migrateCredentials` to state the unlistable case. Add a row to `TestCheckStart_RefusesATentThatCanReadCredentials` (internal/shuttleengine/tentcredentials_test.go) in the shape of `AReadableAreaTokenRefusesTheLaunch` that also sets the old place `root/lym` to mode 0o100 through `permkit.Chmod`, and expects the refusal to name the area token directory and file, not a listing failure. Change `TestCredentialDir_UnreadableOldPlace` (internal/githubclient/credentialdir_test.go), whose outside-a-tent half now expects ErrCredentialMigration from a mode 0o000 old place, to expect `(newDir, nil)` and `OldPlaceTokenFiles()` to return the two fixed-name paths. Unverified: that no hub's grant list adds a read grant on {lym_config} itself (only internal/areaengine/grants.yaml was read); that an area token directory at the old place named for another hub key is unreachable from a tent whose old place lym cannot list (a directory with search but no read permission would let a guessed name open)."
  - id: F12
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/githubclient/transport.go#ErrNoTentRoute
    summary: The tented refusal's way forward names docs/tenter-network.md, which does not exist in this tree; D5 marks it new, and it lives on a sibling branch that this part does not include.
    fix: "Defer to the run's parent, who chooses: accept that the doc lands with the sibling part that writes it, so the reference dangles only until both land; or add docs/tenter-network.md in this part with a section naming LYM_GITHUB_API_URL and the policy's GitHub API route."
  - id: F13
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/shuttleengine/tentcredentials_test.go#TestCheckStart_RefusesATentThatCanReadCredentials
    summary: Acceptance criterion 2 asks for a revival through RevivalWrap that refuses and replays nothing; the test drives revivalLine with an injected check seam instead, which the change description names as a departure no ruling records.
    fix: "Defer to the run's parent, who chooses: accept revivalLine as the tested seam, since RevivalWrap only loads the config layers and the account before calling it with `tenterSeams{}`; or build a RevivalWrap-level test, which needs config dirs with the tenting switch on and a real tenter start, so it belongs to a tier that runs tenter."
prior:
  - id: F1
    status: resolved
    answer: readTargets walks a linked root at its EvalSymlinks target and names each path under the link, and paths() appends the installed area token file and its directory; F11 covers the separate failure that stops a check inside an area before the probe runs.
  - id: F2
    status: resolved
    answer: CredentialDir joins lymdirs.CredentialDirName onto standalonestate.UserStateDir, UserConfigSibling is gone, and lymdirs, githubclient's doc, standalonestate's doc, docs/slack-app.md, the tests and the change description all name the state directory.
  - id: F3
    status: resolved
    answer: answerGitCredential returns nil under tenting.Inside() before resolving any directory, prints no refusal, and TestArea pins that a tented fill gets no password.
  - id: F4
    status: open
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: resolveTentCredentials passes each old-place path and gh's hosts path through absoluteCredentialPath before they feed paths() and refusal.
  - id: F7
    status: resolved
    answer: oldPlaceTokenNames takes a linked area-token- entry as a directory, and migrateTokenFile refuses a non-regular file, which stays listed and gets the replace-the-link way forward.
  - id: F8
    status: resolved
    answer: migrateTokenFile falls back to copyTokenFile on syscall.EXDEV, writing an owner-only temp file, renaming it onto newPath and removing oldPath.
  - id: F9
    status: resolved
    answer: The change description drops the token cache from the warning list and says it ignores a failed move and starts afresh.
  - id: F10
    status: resolved
    answer: The blast radius line reads machine.
---

### [BLOCKING] A check inside a closed area fails on listing the old place before it probes anything

**Location:** `internal/githubclient/credentialdir.go#oldPlaceTokenNames`, failing through `internal/shuttleengine/tentcredentials.go#resolveTentCredentials`

**Issue:** `resolveTentCredentials` calls `githubclient.OldPlaceTokenFiles`, which runs `os.ReadDir` on `standalonestate.UserConfigDir()`, and returns its error, so `checkStart` refuses the start.
Inside a closed area that listing is denied:
`areaengine.Ruleset` grants read on `HubDir`, `TokenDir` and `SlackDir` and the area file's rows, and the default grant list `internal/areaengine/grants.yaml` grants only `{lym_config}/machine.json` under the config directory.
The area keeps `HOME` and drops `XDG_CONFIG_HOME` (`internal/areaengine/env.go`), so the config directory resolves to `~/.config/lym`, which Landlock lets the process open files beneath but not list.
Every tented session launch, code run and revival inside an area therefore fails with "list the token files an older lym left in lym's config directory ... way forward: make that directory readable for this user".
That way forward does not apply inside an area.
The failure comes before `areaToken` is set, so the area token probe F1's fix added never runs there, and the focus directive's first question (a lym inside a closed area) is unanswered by the code.
`TestCheckStart_RefusesATentThatCanReadCredentials`'s area row makes only the credential directory unlistable, not the old place, so it misses this.
The same denied listing makes `CredentialDir` return ErrCredentialMigration on every resolve inside an area, and each caller logs a warning.

### [MEDIUM] The tented refusal names a doc this tree lacks

**Location:** `internal/githubclient/transport.go#ErrNoTentRoute`

**Issue:** Carried from F4, held by the parent with no added decision-record entry settling it.
`ErrNoTentRoute` points at `docs/tenter-network.md`, which is not in this tree.

### [MEDIUM] The revival case drives revivalLine, not RevivalWrap

**Location:** `internal/shuttleengine/tentcredentials_test.go#TestCheckStart_RefusesATentThatCanReadCredentials`

**Issue:** Carried from F5, held by the parent with no added decision-record entry settling it.
Acceptance criterion 2 names a revival through `RevivalWrap`; the test's revival row calls `revivalLine` with a `tenterSeams` whose check runs the real probe outside tenter.

## Rejected

- Placement under the state directory against D4's sibling of the config directory: PATTERN-lym-files' Machine-wide state rule puts state a confined session must not reach under `standalonestate.UserStateDir`, and the constraint wins over the record, as the prompt directs. The diff follows the constraint, and commit e8a51d8 says so in its message.
- The change description's list of callers that log a failed migration leaves out `resolveTentCredentials`, which logs too. That is below BLOCKING and so outside this incremental round's new findings.
- A refusal of an old-place file left by a failed migration (as the test's first row sets up, an unlockable credential directory) names deploying the current lym, which does not clear a permission failure. The wording is D4's own, and the case is below BLOCKING in this incremental round.
- Read roots that are links (`readTargets`), relative `XDG_CONFIG_HOME` or `GH_CONFIG_DIR` (`absoluteCredentialPath`), linked or cross-filesystem old-place files (`migrateTokenFile`, `copyTokenFile`): each is handled as the focus asks, with no token left both readable and unprobed that I found.
- The blast radius `machine` and the door `one-way` match the diff: token files move out of a place older binaries read, and a failed resolve refuses every tented start on the machine.
