# Pick an auto account per fresh session, paced over its five-hour window

`account-five-hour-pacing` · Note · enhancement, claude, dobby

Depends on: [`project-chain-settings`](design-project-chain-settings.md), [`claude-account-followups`](design-claude-account-followups.md)

## Seen (2026-12-01)

Account 2 reached 50% of its five-hour window about one hour into the window, with five to six runs in flight.
At that rate it hits its 75% threshold well before the window resets, and every run then waits out the rest of the window.
Account 1 sat at 81% of its seven-day window, near its 85% threshold, so it could not take the load.

## Idea

Pace the use of an account with a five-hour window over that window, so parallel runs do not spend it in its first hour.
Dobby starts a new run on the account only while fewer runs are in flight on it than the account can carry:

1. Burn per run: the rise in used share over a rolling window, such as the last 15 minutes, divided by the runs in flight then.
2. Budget: the threshold minus the used share, spread over the minutes until the window resets.
3. Runs the account can carry: budget per minute divided by burn per run.

Runs already in flight go on; only new starts wait.
A run that stops halfway on a spent five-hour window costs more than one that never started (operator, 2026-12-01),
so a run's next session also leaves an account that is over its pace for one that is not, at the row boundary, before the limit hits.

For that, an `auto` account is picked per fresh session launch instead of once per task worktree:
each new session, such as a row's producer or a review perch, takes the account with the most room under its pace.
A resume stays on the account it launched under, since its transcript lives in that account's directory,
and a fork stays on its parent's account, since it shares the parent's session.
A fixed account number on a worktree still pins every launch there.
The window's start is its reset time minus five hours, since lym knows only the reset.
Runs burn unevenly, such as a Code-Review with a reviewer fan against a run waiting on the gate,
so the rolling window smooths the estimate but does not remove the spread.
Whether pacing is on, and the rolling window's length, are config keys beside the accounts' usage thresholds.

On 2026-12-01 account 2 spent 50% in 63 minutes with about five runs, 0.16 points a minute per run,
with 25 points left to its threshold over 237 minutes, 0.105 a minute: it could carry about one run.
