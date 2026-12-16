# A tented session can plant files an unconfined Claude session runs

`tent-account-dir-shared` · Note · bug, claude, shuttle

## Seen

A tented agent's policy grants read and write on `${account_dir}`, the Claude config directory of its account.
That directory is shared with Claude Code sessions that run outside the tent.
A tented session can therefore write `settings.json`, a hook or an `rm-guard` wrapper there,
and an unconfined Claude Code session then runs it outside the tent.
The tenter hub's orch raised it on 2026-12-16, while weighing the `claude-rm-guard` exec grant.

## Idea

Give tented sessions a config directory of their own, apart from the one unconfined sessions use,
so nothing a tented session writes there is run outside the tent.
The run finds which files a tented session must share with the account's directory, such as the login,
and how they reach the tented directory without a write path back.
