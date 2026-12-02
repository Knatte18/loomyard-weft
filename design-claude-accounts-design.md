# Claude accounts: lettered hub accounts over numbered machine accounts, forecast pacing, orch and task accounts inherited, shown on the board

`claude-accounts-design` · Task · sketch, claude, config, board, orch, desktop · starting · Worktree-Create

Decision record: [Sketch](decision-claude-accounts-design.md)

The account notes of project `claude-accounts`, bundled into one motif (operator, 2026-12-02).

# lym runs only on named, numbered Claude accounts and logs each in with one verb (`claude-accounts-named-no-default`)

### Operator decisions (2026-12-02)

- lym keeps the default login out of its account handling: every session lym starts, an orch's included, runs on a numbered account, `~/.claude-account<n>`, and never on the default `~/.claude` login.
  `~/.claude` stays the shared directory the account directories link their settings, plugins and `CLAUDE.md` from.
- Only the numbered accounts are logged in and kept logged in; they are per machine.
- Two layers of names:
  - On the machine, an account is its number, `1`, `2`, `3`, the number of its directory `~/.claude-account<n>`.
  - In a hub's config and on its board, an account is a letter, `A`, `B`, `C`, the same on every machine.
    Each machine maps each letter to an account number, per hub, and may map two letters to the same account.
    For example, Neve maps `A` to 1 and `B` to 2, while OSL46, with one Team account, maps both `A` and `B` to 1.
- Logging in is one simple step per account: a verb starts Claude with the account's `CLAUDE_CONFIG_DIR` set,
  given the account's number or letter, and asks which account when given none.
  The operator then types `/login`; lym does not inject it, since a login comes about once a month per account.
- lym seeds one launcher per registered account on the machine's desktop, beside the hub launchers, so a login needs no command line.

### Seen (2026-12-02)

The machine's account directories each hold their own login (`.credentials.json`), history and sessions,
and link `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude`.
`beam.account` accepts `default` beside the numbers, and a `default` launch unsets `CLAUDE_CONFIG_DIR`,
so the default login is one more login to keep alive beside the numbered ones.
Account numbers differ from machine to machine, so a hub's config cannot name an account the same way on every machine.

### Idea

- Drop `default` from `beam.account`: it takes `auto` or an account letter.
- The hub's config lists its account letters; the machine layer maps each letter to a number of `claude.registered_accounts`.
- `lym claude login [<letter>|<n>]` starts Claude on that account's config directory for `/login`,
  and lists the accounts and asks when given none.
- `internal/desktoplauncher` writes `lym-account-<n>` beside `lym-hub-<shortname>`, in the same form per platform,
  running `lym claude login <n>`.
  Registering an account adds its launcher, and removing the account removes it.
  The launchers are per machine, not per hub, since an account is the machine's.
- `lym claude run [<letter>|<n>]` starts an operator's own Claude session on an account the same way.
- `lym claude account show` names each account by its letter and number.

# Account choice forecasts use and paces sessions to fill each window by its reset (`account-threshold-spreads-load`)

### Operator decisions

- (2026-12-01) An account's window thresholds spread the load across accounts; they never block every account.
- (2026-12-02) No hard threshold such as 90% on a window: it is black and white and stops everything at once.
  Account choice instead estimates use from real data and paces sessions,
  so each account's five-hour window reaches about 80–90% as it resets, without reaching its limit.
- (2026-12-02) The registered accounts are treated alike; what differs between them is their windows' use and reset times.
  The same mechanism serves a Max account on Neve and the Team account on OSL46, whose five-hour window fills far more slowly.

### Seen (2026-12-01 and 2026-12-02)

`lym claude account show` reported both accounts with no headroom at once:
account 1 at 90% of its `seven_day` window against a threshold of 90%,
and account 2 at 83% of its `five_hour` window against a threshold of 50%.
With `beam.account: auto`, no account had headroom, so a fresh session had no account to run on
until the orch raised account 2's threshold by hand.
The next morning the orch moved thresholds by hand again, first to spend account 1's weekly quota before its reset,
then to steer new sessions to account 2: a threshold cannot say "use this up before it resets, but do not hit the limit".

On 2026-12-02 the scribe hub, newly set to `auto` on the same machine, started a task on account 1, whose weekly quota was nearly spent:
the usage readings are recorded per hub, the scribe hub had none, and an unread account counts as unused, a tie going to the lower number.

### Built (aecd18158, 2026-12-02)

The `auto` pick no longer takes the lowest use.
It takes the account whose quota would go unused first:
a window's headroom is its threshold (100 without one) less its used percentage,
its pace is that headroom over the hours left to its reset, and the account with the fastest pace wins.
A window under a longer window gets no more headroom than the longer one has left.
This covers the weekly-window point below in part.
What is not built: measured use rates, the forecast, pacing how many sessions run, the target at reset, and readings shared by every hub.

### Idea (what is left)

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

# Pick an auto account per fresh session, paced over its five-hour window (`account-five-hour-pacing`)

### Seen (2026-12-01)

Account 2 reached 50% of its five-hour window about one hour into the window, with five to six runs in flight.
At that rate it hits its 75% threshold well before the window resets, and every run then waits out the rest of the window.
Account 1 sat at 81% of its seven-day window, near its 85% threshold, so it could not take the load.

### Idea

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

# A beam sets its orch's account and its tasks' account apart, both inherited (`task-account-not-inherited`)

### Operator decisions (2026-12-02)

- A project or beam can put itself and every task under it on one account, such as P1 and all its tasks on account 2, or the prime (P0) and everything under it on account 1, and the setting is then inherited all the way down.
- It can also put its own orch session on one account and leave its tasks to `auto` or another account: the orch's account must not force the tasks'.

### Seen (2026-12-02)

On the scribe hub, `beam.account` set to 1 on the prime (P0) put every task under it on account 1: the board showed T1 `account 1 (inherited)`. The orch's account and its tasks' account cannot be set apart.

### Idea

Two settings, each inherited down the project and beam tree:

- `account`: the account of the beam's or prime's own orch session.
- `task_account`: the account of the tasks under it; unset, it follows `account`, so one setting still puts a project and all its tasks on one account.

A nearer project or beam overrides either setting for its subtree, and a task worktree's own row, set with `lym claude account set`, wins over both.
# An orch session runs on the account lym picks for its prime or beam (`orch-follows-beam-account`)

### Seen (2026-12-02)

The prime's orch session ran with no `CLAUDE_CONFIG_DIR`, so it ran on the default `~/.claude` login,
while `lym claude account show` named the prime's row `auto`, running on account 2.
The orch had been relaunched from its stored launch line, which keeps the account it first launched under,
so the row's pick never reached the session.
The operator could move the orch to another account only by `/login` inside the session,
outside every lym mechanism, and an orch left on a nearly spent account stops following up the runs.

### Operator decision (2026-12-02)

An orch session, the prime's and a beam's, runs on an account through lym's own mechanism,
the same `CLAUDE_CONFIG_DIR` export every spawned session gets,
from the moment the beam starts.

### Idea

- Every orch launch, a refresh or distill relaunch included, resolves `beam.account` and exports its `CLAUDE_CONFIG_DIR`,
  instead of reusing the account in its stored launch line.
- `lym beam create` and the beam's first orch launch resolve the beam's account the same way.
- A verb moves a running orch to another account: it records the new account on the prime's or beam's row
  and relaunches the orch session on it, resuming its conversation.

# The board always shows the account a running task uses (`board-shows-picked-account`)

### Seen (2026-12-01)

T27 `gate-reuse-same-tree` ran on account 1 through an `auto` pick, and the board showed no account for it:
the entry's `account` field was empty and the pick lives only in the worktree's account row.
The operator decided on 2026-12-01 that the account a run uses is always shown.
`project-chain-settings` shows a row's picked account in `lym board list --text`,
but the README's and `board.html`'s account column shows only each entry's own value.

### Idea

Wherever the board shows a running task, show the account its sessions run under:
the README, `board.html` and `lym board list --text` show the picked account of an `auto` row beside the setting, such as `auto → 1`.
A task with no row on the rendering machine shows its resolved setting alone.

# Show the quota use of each Claude account where the operator looks (`account-quota-in-overview`)

### Seen (2026-12-01)

lym records the usage windows of each Claude account from the status line of a session on that account, under `_bolt/.lym/claude/`.
`lym claude account show` prints them for each registered account, and only for the windows an account reported.
Since `98729944f` each session's status line also shows its own account's five-hour and seven-day use, leaving out a window with no reading.
On Neve, account 1 is on a plan with no five-hour limit while account 2 has one, and nothing shows that difference.

### Built (aecd18158, 2026-12-02)

The Bolt README's Settings table now has one row per account registered on the rendering machine,
with each window's use, reset and reading age, or that the account has not reported the window,
and a row naming the account a new `auto` worktree gets and why.
Status line readings are stamped with the time they were read.
Neither `lym batten overview` nor `lym beam status` shows the accounts yet.

### Idea (what is left)

Show every registered account in `lym batten overview` and `lym beam status`: per account, each usage window its plan has, the percentage used, when it resets, and when the reading was taken.
Name a window the plan of an account lacks as absent, rather than leaving it out, so a plan with no five-hour limit reads as such.
Mark a reading older than its window as stale.

