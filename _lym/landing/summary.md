# Keep lym's tokens out of every tent; route tented GitHub calls

A tent's policy has to grant lym's per-user config directory for reading, because a tented lym reads the machine record and heddle files there.
Landlock cannot leave out one file inside a read grant.
That means every token file in the config directory was readable from inside a tent.
This change moves those token files to a directory of their own, refuses any tent that can read them, and stops a tented lym from holding a GitHub token at all.

## What changes

**Credential directory.**
GitHub's token cache (`credentials.json`), the Slack token file (`slack.json`) and each closed area's `area-token-<key>/token` now live in `lym-credentials`, under lym's per-user state directory.
That is `lym/lym-credentials` under an absolute `LYM_STATE_HOME`, else under an absolute `XDG_STATE_HOME`, else under `~/.local/state`;
on Windows it is `%LOCALAPPDATA%\lym\lym-credentials`.
A closed area hands its processes `LYM_STATE_HOME`, so inside one the first case applies.
- `lymdirs` names the directory, its migration lock, the Slack token file and the area token directory prefix and file name; the GitHub token cache's name stays in githubclient.
- `standalonestate.UserStateDir` resolves its parent.
- `githubclient.CredentialDir` returns it; `areaengine.TokenFile`, `hubgeom.SlackMachine` and areacli's places resolve token files under it.

Slack's socket lock, presence and peers files stay in the config directory, because an orch's turn hooks inside a tent read and write the presence there.

**Migration.**
Outside a tent, every call to `CredentialDir` first moves the token files an older lym left in the config directory, under a lock from `internal/lock`:
- a file the new place lacks is moved;
- an old-place file newer than the new-place file replaces it;
- an old-place file that is not newer is removed, along with its emptied area token directory.

If nothing is at the old place, no lock is taken and nothing is created.
A file that cannot move stays at the old place, and the others still move.
A token file that is a link stays too, since moving the link would leave the token at its target; a link named as an area token directory is taken as one.
A move across filesystems copies the file and removes the old one.
A config directory the process may not list, as inside a closed area, is left as it is and is no error.
A failed move comes back as an error matching `ErrCredentialMigration`, together with the directory.
Callers that can go on log a warning and continue: `hubgeom.SlackMachine`, areacli's places, the area git credential helper, the area token install in `cmd/lym` and the tent check.
The token cache ignores a failed move and starts afresh in the credential directory.
Inside a tent, `CredentialDir` reads neither place and creates nothing.

**Read probe in the three tent checks.**
`tenting.Confinement.Check` takes a second list of paths and probes them for reading from inside the tent.
A directory counts as readable when it can be listed, and a file when it can be opened for reading.
The check walks each directory from outside, so every file and directory under it is probed too.
A directory that is a link is walked at its target, each path named under the link; the walk follows no further link.
Readable paths come back in the new `Check.Readable` field.
`shuttleengine.checkStart` serves the session launch check, the code-run check and the revival check.
In each of them it now:
1. resolves the credential directory, which runs the migration;
2. creates the directory if it is missing, so a grant that would cover it is caught before any token lands there;
3. probes the directory, each token file still at the old place, and gh's `hosts.yml`, each as an absolute path;
4. inside a closed area, also probes the area's token directory and file by name, since the lym there cannot list the credential directory.

A closed area also denies listing the config directory, so a check there probes `credentials.json` and `slack.json` at the old place by name.
Outside an area, a config directory that cannot be listed refuses the start, since it could hide an area token directory a tent opens by name.

Any readable path refuses the start, and a refused revival replays nothing.
The refusal names each path and its way forward:
- for a file at the old place: deploy the current lym to every hub of the machine and start again;
- for a link at the old place: replace it with the file it links to and start again;
- for anything else: grant no path that covers it, then approve the policy.

**GitHub calls inside a tent.**
A process carrying the tent mark (`LYM_TENTED`) sends GitHub API calls to the base URL in `LYM_GITHUB_API_URL`, the policy's GitHub API route, which adds the credential.
It sends no `Authorization` header, reads no token and never runs `gh`.
With the variable unset, every call fails with `ErrNoTentRoute`, which names the variable and `docs/tenter-network.md`.
The area git credential helper answers nothing inside a tent.
Outside a tent nothing changes.

`docs/slack-app.md` names the new place of `slack.json`.

## Design decisions

- **Migration failures do not stop callers.**
  A file a failed move leaves at the old place is probed at every start, and a tent that can read it does not start.
  Areas and Slack keep working while a file cannot be moved, for example a token file that is a link.
- **The tent checks probe the old place as well as the new directory.**
  An older lym binary on another hub of the machine can write a token file at the old place mid-session,
  and a running tent reads it until the next check moves it or refuses.
  The new directory has no such window, since a tent that can read it does not start.
- **githubclient imports `tenting`, `lock` and `lymdirs`.**
  The leaf allowlist admits them.
  None of them imports githubclient, so there is no cycle.
- **The credential directory sits under the per-user state directory, not beside the config directory.**
  PATTERN-lym-files' Machine-wide state rule places state a confined session must not reach there.
  The old place is still read where the old code wrote it.
- **The tested revival seam is `revivalLine`, not `RevivalWrap`.**
  `RevivalWrap` only loads the config layers and the account, then calls `revivalLine` with `tenterSeams{}`.
  The test probes for real outside tenter, so this user's file modes stand in for the policy's grants.

## Tests

- `githubclient`:
  - `TestCredentialDir_MovesOldPlaceTokens` covers each migration case.
  - `TestCredentialDir_UnreadableOldPlace` checks that a tent reads neither place, and that an unlistable old place is no failed move and is listed by name only inside an area.
  - `TestCredentialDir_LinkedOldPlaceTokens` checks that a linked area token directory moves its token, and a linked token file stays while the others move.
  - `TestCacheDirRedirection_HonoursOverride` checks the directory sits under the state directory and ignores a relative `XDG_STATE_HOME`.
  - `TestNew_InsideATentUsesThePolicyRoute` checks the tented route: no `Authorization` header, and a refusal while the variable is unset.
- `tenting`: `TestConfinement_CheckProbesReads` covers the read probe, a link to a directory included.
- `shuttleengine`: `TestCheckStart_RefusesATentThatCanReadCredentials` covers the session launch and the revival:
  - a token file left readable at the old place after the check's own migration, an area token included, is refused;
  - a readable credential directory with no token file in it is refused;
  - an area token readable while neither the credential directory nor the config directory can be listed is refused;
  - a start whose tent can read neither is let through.
- `areacli`: `TestArea` checks that the area git credential helper answers no password inside a tent.
- The Slack and area path tests in `hubgeom` and `areacli` now expect the new token location.

## To check by hand

- **Starts inside a closed area** (`OldPlaceTokenFiles` in `internal/githubclient/credentialdir.go`, read by `resolveTentCredentials`).
  An area denies listing the config directory; the old place is then probed by the two fixed names only when an area token is installed, and the migration skips an unlistable old place silently.
  Confirm that a tented session launch, code run and revival inside a real area start.
  Judge whether a read grant on the config directory inside an area exposes old-place token files the check does not probe:
  there it probes only `credentials.json` and `slack.json` by name, and only while they exist, and never another hub's `area-token-*` directory.
  The test covers this only through file modes outside a real area.
- **The tented refusal names `docs/tenter-network.md`** (`ErrNoTentRoute` in `internal/githubclient/transport.go`).
  The file is not in this branch's tree; it is on `main` from c9dc0a4cc.
  Confirm it exists on the merge result and names `LYM_GITHUB_API_URL` and the GitHub API route.
- **The revival refusal is driven through `revivalLine`, not `RevivalWrap`** (`TestCheckStart_RefusesATentThatCanReadCredentials`).
  No test starts a real revival through `RevivalWrap` under tenter.
  Confirm a revival whose policy grants the credential directory is refused and replays nothing.
- **A token file a failed migration left at the old place** gets the way forward of deploying the current lym, which does not clear a permission failure.
  Weigh whether that wording needs its own case.

## Merge danger

**Door:** one-way
**Blast radius:** machine
