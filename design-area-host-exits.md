# Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside

`area-host-exits` · Task · feature, termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle · draft

Decision record: [Sketch](decision-area-host-exits.md)

Depends on: [`area-abi9-proof`](design-area-abi9-proof.md), [`landlock-trial-binaries`](design-landlock-trial-binaries.md)

Builds Stage 2 of P7's decision record: D13.
It starts only after the operator's stop of D14 step 3, at which the operator decides whether the Stage 1 area works well enough to go on.
Until it lands, the operator opens windows, hibernates and deploys by hand from a host shell (D14 step 4).

## Builds

- D13 `window`: takes the name of a worktree that is a direct child of the hub root, opened with `openat2`,
  `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH`, and builds the title from the name.
  It runs Konsole with `--separate` and the host's `lym reed attach`, given the hub root, the hub key and the worktree's name, and no shell after it;
  that attach takes the hub from its arguments and `fchdir`s into the worktree.
  The placement child `lym area place-window` places the window with lym's built-in desktop defaults, its cwd the area state directory.
  `lym reed window` routes to the verb inside an area.
- D13 `hibernate`: `lym hibernate request` pauses every session as today, then asks the verb, which runs `systemctl hibernate` alone.
- D13 `deploy`: Batten's Land row records a pending deploy through the verb, with a notice naming `lym area deploy`.
  `lym area deploy` clones `https://github.com/<repository>.git` into the area state directory and fetches the area file's `deploy_branch`;
  it refuses a commit not on that branch, naming the wait for the landing's push and `lym area deploy --drop`;
  with no last deployed commit recorded it refuses, naming `lym area deploy --since <commit>`.
  It shows the commits and diff stat from its clone, asks for confirmation,
  and only then runs the area file's `deploy` command with the host's toolchain and Go caches.
  It takes neither the URL nor the branch from any hub record.
- D13: `lym ide` refuses inside an area, naming the reason.

## Takes

The core part's supervisor verb protocol and attach client, and the area file loader with its `repository`, `deploy` and `deploy_branch` keys (D2).

## Packages

- internal/areaengine
- internal/areacli
- internal/termwindow
- internal/reedcli
- internal/hibernatecli
- internal/battenshed
- internal/battencli
- internal/idecli

## Landlock area: allow list for per-account Claude config directories

Imported from [issue #356](https://github.com/Knatte18/loomyard/issues/356).

### Seen

The Landlock allow list in `docs/research/platform/landlock-area-2026-11-23.md` grants `~/.claude` and `~/.claude.json` read-only and has the area use its own Claude config directory through `CLAUDE_CONFIG_DIR`.
It was written before `claude.accounts` (`docs/reference/claude-accounts.md`): lym now sets `CLAUDE_CONFIG_DIR` per account, each account has its own login in `<config_dir>/.credentials.json`, and a session writes to its account directory (transcripts, history, `.claude.json`, and the OAuth token on refresh).

Two consequences the research does not cover:

- An area-only copy of an account directory carries a copy of the login.
  A copy of `.credentials.json` shares one refresh token with the original, so the first refresh by either side can log the other out.
  Each account directory needs its own `/login`, or the real directory is granted write.
- The account directories link `plugins` and `settings.json` to `~/.claude`, and the hooks in `settings.json` and the plugins run inside every agent session.
  Landlock resolves a rule by the object it names, so a write grant on an account directory does not grant a write through the link, and a read grant on the targets keeps the persistence exit closed.
  That holds only if the grant names the link targets read-only and nothing broader.

### Idea

- Add the account directories to the area's derived paths, from `claude.accounts` and the worktree's resolved account, with write access to the directory a session runs under and read-only access to the linked `plugins` and `settings.json` targets.
- Decide how the credentials file is written: one write grant on the account directory, or on the file alone if Claude Code does not replace it by rename in the same directory (not checked).
- Say in the area's docs that an agent reads its own account's token whatever the area does, since the session needs it; the area keeps it from reading the other accounts' directories, `gh` and SSH keys.
- Probe one Claude Code session under the area's ruleset on Neve, with a token refresh, before the allow list is final.
