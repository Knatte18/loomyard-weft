# Report the Claude Code OAuth refresh margin read from its binary

The login renewers in `internal/shuttleengine/loginrestart.go` and `internal/dobbyengine/logins.go` act once an access token expires within `loginRenewAhead`, 15 minutes.
They run `claude auth status` and judge by the credentials file afterwards.
Nothing showed that Claude Code refreshes a token that is still valid but expires within 15 minutes;
if it refreshes only inside a shorter margin, the renewers start the command every 30 to 60 s until that margin.

This change adds `docs/research/claude/token-refresh-margin-2026-12-11.md`, a study of the newest installed Claude Code, 2.1.345, read as data with `strings` and `grep`,
and lists it in `docs/research/README.md` under `claude`.

## Findings

- The program's application code is compiled JavaScriptCore bytecode (`// @bun @bytecode` headers).
  String literals and identifiers are readable; numeric constants and comparisons are not.
- No `expiresAt` occurrence belongs to the OAuth credentials, and no five-minute literal or `Date.now()` sits near a token expiry,
  so the margin is not in the program's text.
- Log strings such as `auth: scheduling proactive refresh in` and `auth: token still valid (cross-process refresh or not yet due)` show a proactive, cross-process refresh exists,
  in a background daemon's scheduler, without its margin.
- Nothing in the strings ties `claude auth status` to a refresh or rules one out.

## Design decisions

- No code changed: the margin was not found, so `loginRenewAhead` stays at 15 minutes in both files, as the requirement asks for that case.
- The report names what would settle the question: disassembling the OAuth module's bytecode, or watching `expiresAt` across a `claude auth status` run on a live account near expiry.

## Merge danger

**Door:** two-way
**Blast radius:** docs
