---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer-report

F4 and F5 are `decision`-class and stay with the parent; no ruling on either reached this round.

## Changes

Commits:
- `6fd725ba0` — F1, F6.
- `e8a51d8eb` — F2, F3, F7, F8.
- `683e19e8d` — self-check findings.

The change-description edits for F2, F9 and F10 are in `_lym/landing/summary.md`, which is left uncommitted because `_lym` records belong to the loop.
`lym loom validate-description` reports ok.

- **F1** (fixed as proposed, plus one test row).
  - `githubclient.AreaTokenFile()` is new.
  - `tentCredentials` gains `areaToken`, and `paths()` adds the area's token directory and file when it is set.
  - `readTargets` walks a directory root through `filepath.EvalSymlinks` and names each path under the link.
  - `TestConfinement_CheckProbesReads` gains a link to `openDir`.
  - `TestCheckStart_RefusesATentThatCanReadCredentials` gains `AReadableAreaTokenRefusesTheLaunch`: a credential directory with mode 0o100, which can be passed through but not listed, as inside an area, with the area token installed.
  - The review's unverified fact: `installAreaSeams` runs for every non-test command (`cmd/lym/main.go:367`), ahead of any session start inside an area.
- **F2** (fixed as proposed).
  - `CredentialDir` resolves `UserStateDir()/lym-credentials`, and `ErrNoCredentialDir` names `XDG_STATE_HOME`.
  - `UserConfigSibling`, its doc lines and `TestUserConfigSibling` are deleted.
  - Docs updated: `lymdirs` (`dirs.go` and `doc.go`), `standalonestate/doc.go`, `githubclient/doc.go` and `docs/slack-app.md`.
  - Tests updated: the githubclient credential-directory and cache tests, `TestSlackGeometry`, `TestSlackMachine`, `TestCheckStart_RefusesATentThatCanReadCredentials`, and the two credential paths in areacli's `TestArea`.
  - The commit message states that PATTERN-lym-files' Machine-wide state rule overrides the decision record's placement.
  - The review's unverified fact (no policy grants the per-user state directory for reading) is still unverified. The hub has no `_bolt/_tenter/grants.yaml`, and no policy on this machine or in the repository grants it. A policy that grants the whole state directory would have every start refused by the read probe, loudly.
- **F3** (fixed as proposed).
  - `answerGitCredential` answers nothing when `tenting.Inside()`, after the protocol and host test.
  - The help text says so.
  - `TestArea/GitInTheAreaTakesTheAreasTokenAlone` runs `git credential fill` with `LYM_TENTED=1` and expects no password line.
  - The area resets the host's helper list, so no other helper answers.
- **F6** (fixed as proposed). The old-place paths and gh's hosts path go through `filepath.Abs` in `absoluteCredentialPath`, whose error names setting the variables to absolute paths.
- **F7** (fixed as proposed, plus three changes).
  - As proposed: a link named `area-token-*` is taken as a directory, and `migrateTokenFile` refuses a non-regular file with an error naming it.
  - Added: `migrateCredentials` moves the remaining files when one fails, joining the errors, so one link no longer blocks the rest.
  - Added: a link to a file named `area-token-*` (ENOTDIR) holds no token.
  - Added in the self-check: a token beneath it whose presence cannot be read is listed instead of failing.
  - New test `TestCredentialDir_LinkedOldPlaceTokens`.
- **F8** (fixed as proposed). On `syscall.EXDEV`, `copyTokenFile` writes an owner-only temp file beside the new path, renames it on, then removes the old file. No test: no tier offers two filesystems for a rename to cross.
- **F9, F10** (fixed as proposed). The token cache is dropped from the callers that warn, a sentence says it starts afresh, and the blast radius is `machine`. The description also now covers F1, F2, F3, F7 and F8 and their tests.

Red checks, each run through `lym gate test` with its tier and filter:
- `TestConfinement_CheckProbesReads` failed with the root walked unresolved: the `link-open/token` entry was missing.
- `TestCheckStart_RefusesATentThatCanReadCredentials/AReadableAreaTokenRefusesTheLaunch` failed with the area token paths dropped from `paths()`: the start error was nil.
- With the credential directory put back beside the state directory, these failed on the wrong path:
  - `TestCredentialDir_MovesOldPlaceTokens`
  - `TestCredentialDir_UnreadableOldPlace`
  - `TestCredentialDir_LinkedOldPlaceTokens`
  - `TestCacheDirRedirection_HonoursOverride`
  - `TestSlackGeometry`
  - `TestSlackMachine`
  - four rows of `TestCheckStart_RefusesATentThatCanReadCredentials`
- `TestCredentialDir_LinkedOldPlaceTokens` failed with the link case and the regular-file check removed, at lines 171, 174, 175, 177 and 180.
- `TestArea/GitInTheAreaTakesTheAreasTokenAlone` (tier2, on the farm) failed with the tent check disabled: the answer held `password=area-token-value`.
- Every break was restored, and `git status` showed a clean tree before the next commit.

Gate: tier1 passed over githubclient, standalonestate, hubgeom, shuttleengine, lymdirs, areacli, tenting and slackcli, and again after the self-check fixes. The tier2 `TestArea` git-credential subtest passed on the farm.

## Self-check

- fix-code-correctness, MEDIUM: a linked old-place token file is refused with the "deploy the current lym" way forward, which cannot clear it. Fixed: `refusal` sorts linked old-place paths into their own group, whose way forward is replacing the link with its file.
- fix-proposal, MEDIUM: the same finding as the previous one, merged. Fixed by the same change.
- fix-code-correctness, LOW: an old-place `area-token-*` link whose target cannot be read made `OldPlaceTokenFiles` fail, refusing every start. Fixed: such a token is listed, so its move reports it and the probe covers it.
- fix-code-consistency, LOW: the `checkStart` doc in `tenter.go` did not name the area token paths. Fixed.
- fix-code-consistency, LOW: the hubgeom tests' text said "no credential directory" for a refusal that now comes from the config directory. Fixed: the text now says "no per-user config directory".

## Disputed

None.

## Deferred

None.

## Rulings

None.
