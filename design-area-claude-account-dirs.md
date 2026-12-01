# Landlock area: allow list for per-account Claude config directories

`area-claude-account-dirs` · Note · enhancement, claude, shuttle

Imported from [issue #356](https://github.com/Knatte18/loomyard/issues/356).

## Seen

The Landlock allow list in `docs/research/platform/landlock-area-2026-11-23.md` grants `~/.claude` and `~/.claude.json` read-only and has the area use its own Claude config directory through `CLAUDE_CONFIG_DIR`.
It was written before `claude.accounts` (`docs/reference/claude-accounts.md`): lym now sets `CLAUDE_CONFIG_DIR` per account, each account has its own login in `<config_dir>/.credentials.json`, and a session writes to its account directory (transcripts, history, `.claude.json`, and the OAuth token on refresh).

Two consequences the research does not cover:

- An area-only copy of an account directory carries a copy of the login.
  A copy of `.credentials.json` shares one refresh token with the original, so the first refresh by either side can log the other out.
  Each account directory needs its own `/login`, or the real directory is granted write.
- The account directories link `plugins` and `settings.json` to `~/.claude`, and the hooks in `settings.json` and the plugins run inside every agent session.
  Landlock resolves a rule by the object it names, so a write grant on an account directory does not grant a write through the link, and a read grant on the targets keeps the persistence exit closed.
  That holds only if the grant names the link targets read-only and nothing broader.

## Idea

- Add the account directories to the area's derived paths, from `claude.accounts` and the worktree's resolved account, with write access to the directory a session runs under and read-only access to the linked `plugins` and `settings.json` targets.
- Decide how the credentials file is written: one write grant on the account directory, or on the file alone if Claude Code does not replace it by rename in the same directory (not checked).
- Say in the area's docs that an agent reads its own account's token whatever the area does, since the session needs it; the area keeps it from reading the other accounts' directories, `gh` and SSH keys.
- Probe one Claude Code session under the area's ruleset on Neve, with a token refresh, before the allow list is final.
