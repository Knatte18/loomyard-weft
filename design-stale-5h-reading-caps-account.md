# A stale 5-hour reading after its window reset caps an account at two sessions

`stale-5h-reading-caps-account` · Task · bug, claude, batten · running · Code-Burler-Review

Imported from [issue #403](https://github.com/Knatte18/loomyard/issues/403).

## Seen

A hub on one account ran two task runs, and a third released task did not start.
`lym beam status` showed it as `waits on account room on A [1]`, and the account lines read:

```
A [1]  5h  0% · read 13h 39m ago · stale · forecast 0% · resets in 0m
       7d  27% · read 0m ago · forecast 27%
next auto: A [1]: no account with a login admits the session, and it ranks first of them though no rate is measured on it yet,
  and 2 sessions run or are reserved on it, the most an account without one takes
```

The 5-hour window's reading was taken before its reset, so it is stale, and the account is treated as having no measured rate.
An account without a measured rate takes at most two sessions.
The weekly window was read the same minute at 27 %, and the account was far from either limit.
Nothing refreshes the stale 5-hour reading while the two running sessions work, so the third run waits until one of them ends.

## Expected

A 5-hour reading whose window has reset since it was taken reads as 0 % used, not as an unknown rate.
An account whose weekly window was read fresh, and whose 5-hour window has reset, admits sessions up to its normal bound.
When lym does need a fresh reading before it admits a session, it takes that reading itself, rather than waiting for a running session to end.

## Workaround

None; the run waits until a running session on the account ends.