# Refuse a session launch whose tent can write lym-run files

`tent-policy-probe` · Task · enhancement, shuttle, claude

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md), [`worktree-config-no-exec`](design-worktree-config-no-exec.md)

## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 9, 12, 13 and 14):
some paths lym runs outside a tent are closed only when the tent's policy keeps their files read-only.
lym agents never edit `_tenter/`, so lym cannot write that policy; it can check it.

## What to build

At the check start before each LLM session launch, probe through tenter, with the session's own config,
whether the session can write any of:

- the account's Claude plugin tree, whose SessionStart hooks lym runs;
- Bolt's `_lym/config/` and `.lym/config/`;
- the account's `settings.json` and `.credentials.json`;
- lym's install directory, which the daemons re-execute;
- the prebuilt `lym` binaries under Bolt's `.lym/gate/`, which other strands' gate runs execute (`gateslot/pool.go`);
- the `.git/config`, `config.worktree` and `hooks/` of the code repository, the records store and Bolt.

A writable path refuses the launch with an error naming the path and the policy file to change,
the same way the launch reports a tenter refusal.
Only while `shuttle.tenting` is on.
