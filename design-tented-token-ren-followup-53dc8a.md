# Verify claude auth status renews a token 15 minutes before expiry

`tented-token-ren-followup-53dc8a` · Task · enhancement, shuttle, claude · starting · Worktree-Create

## Seen

The renewal ahead of expiry, in `internal/shuttleengine/loginrestart.go` and `internal/dobbyengine/logins.go` (`loginRenewAhead`, 15 minutes),
runs `claude auth status` on the account's config directory and judges by the credentials file afterwards.
Nothing shows that Claude Code replaces an access token that is still valid but expires within 15 minutes.
If it refreshes only inside a shorter margin of its own, the renewers spawn the command every 30 to 60 s until that margin.

## The study

No run agent can use a live account, so the study reads Claude Code's installed program instead of running it.

- Read the installed Claude Code under `~/.local/share/claude/versions/` (the newest version) as data, with `strings` and `grep`:
  find the margin before `expiresAt` inside which it refreshes the OAuth access token,
  and whether `claude auth status` goes through that refresh.
- Never run `claude` itself, and never read or print any file under a Claude config directory, such as `.credentials.json`.
- One input: the newest installed version. No other programs run.
- The writer commits a report under `docs/` naming the margin found, the evidence lines and how sure the reading is.
- When the margin is found and is shorter than 15 minutes, set `loginRenewAhead` in both files to fit inside it, with a comment naming the report;
  when it cannot be found, change no code and say so in the report.
