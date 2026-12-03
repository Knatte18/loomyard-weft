# Admission spends a five-hour window from its start

`pacing-front-load-window` · Task · enhancement, claude · running · Code-Burler-Review

## Seen (2026-12-03, operator)

Account B's five-hour window reset at 17:50 UTC.
An hour later it stood at 16% used with five sessions, and admission refused a sixth:
the forecast counted the burn over the whole horizon to the 22:50 reset, 103% with the session against a 95% target.
Account A has no five-hour window, so every other run went to A.

The operator shuts the machine down in the evening.
Room left in a five-hour window when the machine goes off, or at the reset, is lost,
while room spent early is never wasted: the worst case of spending too early is sessions waiting near the window's end.
The operator wants the window spent from its start, as much as it allows.

As a stopgap the orch set `claude.pacing.horizon=2h` and `claude.pacing.five_hour_target=100` on Neve's machine layer.

## Idea

Make admission front-load each five-hour window by default, so a fresh window takes sessions as fast as its limit allows,
instead of spreading the forecast burn evenly to the reset.
For example, count the burn over a short span early in a window and up to the reset only near its end,
or admit while the window's used share stays under a target that falls as the window ages.
Document the rule in `docs/reference/claude-accounts.md`, and once it lands remove the stopgap keys from Neve's machine layer.
