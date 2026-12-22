# Silence scribe's session reminder through scribe's own variable

`scribe-reminder-switch` · Note · enhancement, claude, reed

Lym uses scribe, and scribe must know nothing of lym.
Scribe's `SessionStart` hook breaks that: it asks a session to load `scribe:conversation` and `scribe:prose`,
and stays silent when `LYM_STRAND_NAME` is set, because lym sends a skill-load turn of its own.
The operator called this the wrong way round on 2026-12-22.

## Idea

Scribe offers a switch of its own, the environment variable `SCRIBE_NO_SESSION_REMINDER`, which any launcher may set.
Lym sets it to `1` in the environment of every Claude session it launches, beside the variables it already exports there.
Then scribe's hook reads its own variable alone.

Dropping the check with nothing in its place would be worse:
every launched session would be told to load both skills on top of its own list, after each compact too,
also a role whose list leaves `scribe:conversation` out, such as `ahead-check`.

## Order

Lym's part lands and is deployed first; scribe's hook and its README change after that.
In the other order launched sessions load the skills twice until lym is deployed.

## Done when

- A Claude session lym launches or resumes has `SCRIBE_NO_SESSION_REMINDER=1` in its environment.
