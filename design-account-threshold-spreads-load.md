# Account choice forecasts use and paces sessions to fill each window by its reset

`account-threshold-spreads-load` · Note · bug, claude

## Operator decisions

- (2026-12-01) An account's window thresholds spread the load across accounts; they never block every account.
- (2026-12-02) No hard threshold such as 90% on a window: it is black and white and stops everything at once.
  Account choice instead estimates use from real data and paces sessions,
  so each account's five-hour window reaches about 80–90% as it resets, without reaching its limit.
- (2026-12-02) The registered accounts are treated alike; what differs between them is their windows' use and reset times.
  The same mechanism serves a Max account on Neve and the Team account on OSL46, whose five-hour window fills far more slowly.

## Seen (2026-12-01 and 2026-12-02)

`lym claude account show` reported both accounts with no headroom at once:
account 1 at 90% of its `seven_day` window against a threshold of 90%,
and account 2 at 83% of its `five_hour` window against a threshold of 50%.
With `beam.account: auto`, no account had headroom, so a fresh session had no account to run on
until the orch raised account 2's threshold by hand.
The next morning the orch moved thresholds by hand again, first to spend account 1's weekly quota before its reset,
then to steer new sessions to account 2: a threshold cannot say "use this up before it resets, but do not hit the limit".

On 2026-12-02 the scribe hub, newly set to `auto` on the same machine, started a task on account 1, whose weekly quota was nearly spent:
the usage readings are recorded per hub, the scribe hub had none, and an unread account counts as unused, a tie going to the lower number.

## Built (aecd18158, 2026-12-02)

The `auto` pick no longer takes the lowest use.
It takes the account whose quota would go unused first:
a window's headroom is its threshold (100 without one) less its used percentage,
its pace is that headroom over the hours left to its reset, and the account with the fastest pace wins.
A window under a longer window gets no more headroom than the longer one has left.
This covers the weekly-window point below in part.
What is not built: measured use rates, the forecast, pacing how many sessions run, the target at reset, and readings shared by every hub.

## Idea (what is left)

- An account's usage is a fact of the machine, not of a hub: every hub on the machine reads and records the same readings.

- Collect the use rate from the status line readings lym already records:
  percentage points per hour of a window, per session and per kind of session (row, agent role, model),
  and the number of sessions running on the account at the time.
- Forecast each window from its current use, the sessions running on it and their measured rates, up to its reset.
- Pick the account for a new session, and pace how many sessions run, so each five-hour window's forecast lands near a target,
  such as 80–90% at its reset, rather than past 100% before it.
  A session that would push the forecast past the limit waits or goes to another account; one that leaves quota unused starts.
- For the weekly window, quota left at its reset is lost, so the account whose week resets first is spent first,
  within the five-hour pacing.
- Only a real usage limit closes an account; a forecast never stops a running session.
