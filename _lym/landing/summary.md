# Keep lym's tokens out of every tent; route tented GitHub calls

A tent's policy has to grant lym's per-user config directory for reading, because a tented lym reads the machine record and heddle files there.
Landlock cannot leave out one file inside a read grant.
That means every token file in the config directory was readable from inside a tent.
This change moves those token files to a directory of their own, refuses any tent that can read them, and stops a tented lym from holding a GitHub token at all.

## What changes

**Credential directory.**
GitHub's token cache (`credentials.json`), the Slack token file (`slack.json`) and each closed area's `area-token-<key>/token` now live in `lym-credentials`, beside lym's per-user config directory.
That is `~/.config/lym-credentials`, `$XDG_CONFIG_HOME/lym-credentials` or `%LOCALAPPDATA%\lym-credentials`.
- `lymdirs` names the directory, its migration lock and the moved file names.
- `standalonestate.UserConfigSibling` resolves the path by the absolute config-directory rule.
- `githubclient.CredentialDir` returns it.
Slack's socket lock, presence and peers files stay in the config directory, because an orch's turn hooks inside a tent read and write the presence there.

**Migration.**
Outside a tent, every call to `CredentialDir` first moves the token files an older lym left in the config directory, under a lock from `internal/lock`:
- a file the new place lacks is moved;
- an old-place file newer than the new-place file replaces it;
- an old-place file that is not newer is removed, along with its emptied area token directory.

If nothing is at the old place, no lock is taken and nothing is created.
A failed move comes back as an error matching `ErrCredentialMigration`, together with the directory.
Callers that can go on log a warning and continue: the token cache, `hubgeom.SlackMachine`, areacli's places, the area git credential helper and the area token install in `cmd/lym`.
Inside a tent, `CredentialDir` reads neither place and creates nothing.

**Read probe in the three tent checks.**
`tenting.Confinement.Check` takes a second list of paths and probes them for reading from inside the tent.
A directory counts as readable when it can be listed, and a file when it can be opened for reading.
The check walks each directory from outside, without following links, so every file and directory under it is probed too.
Readable paths come back in the new `Check.Readable` field.
`shuttleengine.checkStart` serves the session launch check, the code-run check and the revival check. In each of them it now:
1. resolves the credential directory, which runs the migration;
2. creates the directory if it is missing, so a grant that would cover it is caught before any token lands there;
3. probes the directory, each token file still at the old place, and gh's `hosts.yml`.

Any readable path refuses the start, and a refused revival replays nothing.
The refusal names each path and its way forward:
- for a file at the old place: deploy the current lym to every hub of the machine and start again;
- for anything else: grant no path that covers it, then approve the policy.

**GitHub calls inside a tent.**
A process carrying the tent mark (`LYM_TENTED`) sends GitHub API calls to the base URL in `LYM_GITHUB_API_URL`, the policy's GitHub API route, which adds the credential.
It sends no `Authorization` header, reads no token and never runs `gh`.
With the variable unset, every call fails with `ErrNoTentRoute`, which names the variable and `docs/tenter-network.md`.
Outside a tent nothing changes.

`docs/slack-app.md` names the new place of `slack.json`.

## Design decisions

- **Migration failures do not stop callers.** A file that stays at the old place cannot reach a tent: the read probe refuses any start whose tent can read it.
  Areas and Slack keep working while a file cannot be moved, for example under an area's confinement.
- **The tent checks probe the old place as well as the new directory.** An older lym binary on another hub of the machine can write a token file at the old place mid-session.
  The next check moves it, or refuses if it is still readable.
  The new directory has no such window, since a tent that can read it does not start.
- **githubclient imports `tenting`, `lock` and `lymdirs`.** The leaf allowlist admits them.
  None of them imports githubclient, so there is no cycle.
  `standalonestate` stays stdlib-only: the caller passes in the directory name.
- **The credential directory follows the absolute rule.** A relative `XDG_CONFIG_HOME` is ignored in favour of `$HOME/.config`, because a Landlock grant and a probe need an absolute path.
  The old place is still read where the old code wrote it.
- **The tier1 test drives `revivalLine` instead of `RevivalWrap`.** `RevivalWrap` is a closure that loads the config layers and calls `revivalLine`.
  The test probes for real outside tenter, so this user's file modes stand in for the policy's grants.

## Tests

None of these tests were run while the change was made; the verify run on the committed tree runs them.
- `githubclient`, tier0:
  - `TestCredentialDir_MovesOldPlaceTokens` covers each migration case.
  - `TestCredentialDir_UnreadableOldPlace` checks that a tent reads neither place and that a failed move outside a tent reports `ErrCredentialMigration`.
  - `TestNew_InsideATentUsesThePolicyRoute` checks the tented route: no `Authorization` header, and a refusal while the variable is unset.
- `tenting`, tier1: `TestConfinement_CheckProbesReads` covers the read probe.
- `shuttleengine`, tier1: `TestCheckStart_RefusesATentThatCanReadCredentials` covers the session launch and the revival:
  - a token file left readable at the old place after the check's own migration, an area token included, is refused;
  - a readable credential directory with no token file in it is refused;
  - a start whose tent can read neither is let through.
- `standalonestate`: `TestUserConfigSibling`.
- The Slack and area path tests in `hubgeom` and `areacli` now expect the new token location.

## Merge danger

**Door:** one-way
**Blast radius:** credentials
