# Numbered Claude accounts, most-quota pick and an entry account field

## What changes

Claude accounts are now numbered.
Account `<n>` is the login in `~/.claude-account<n>`, derived from the number and never configured.
`default` is the login in `~/.claude`, run with no `CLAUDE_CONFIG_DIR`.

`claude.registered_accounts` is a new machine-layer map from account number to its `windows`,
the per-window used percentage at or above which a pick passes the account over.
The numbers it lists are the hub's registered accounts.
A fixed number must be listed, and `auto` picks among all of them.
Names, `config_dir`, weights and the pick counters are gone.

The old `accounts` and `account_pins` keys join the claude spec's `RetiredKeys` as machine keys.
A machine file that still holds them loads as if it did not, so no launch is refused after a deploy.
The load logs one warning per process, file and key set.
It names `lym config claude --layer machine` with one `--unset` for each of the two keys the file holds.

The pick replaces the weighted pick at worktree creation, at a launch and as the target of `SwitchAccount`.
Candidates are the registered numbers whose directory holds a login.
An account blocked by a recorded usage limit, or with a window at or above its threshold before that window's reset, is passed over.
Each remaining account is judged on every window its plan reports, by its highest used percentage over its unexpired readings.
The lowest use wins, an account with no reading counts as 0, and a tie goes to the lower number.
When every candidate is passed over, every pick but the switch takes the candidate whose latest block ends first.
The switch excludes the launched account and leaves the worktree waiting.
With no candidate at all, resolution stops and names `claude.registered_accounts`.

The status line reads `<account>: [5h: <n>%] [7d: <n>%]`, for example `account2: [5h: 1%] [7d: 0%]`.
A window with no reading is left out.
Every Claude session lym launches gets the line, whatever its account, also in a hub that registers none.
`lym claude statusline` records readings for `default` and the registered numbers only.
`lym claude account set` takes a registered number in place of a name.

The transcript search covers `~/.claude`, the registered numbers' directories, the account the worktree's row names,
and the `config_dir` an `account.json` records for a session launched before this change.

Boards gain an `account` field on `boardengine.Task`, stored as text, empty meaning unset.
A task, a note and a plain project carry it, and a note keeps its value on promotion.
A value is `default`, `auto` or a positive decimal integer, given as text or a JSON number.
Anything else is refused, naming the three forms.
`lym board upsert` takes `account`, and `lym board promote` takes `--account`.
Both pass the caller check that `run_settings` and `profile` already pass.
On the entry's owner machine, both refuse a number `claude.registered_accounts` does not list,
naming a registered number, `default`, `auto` or `lym config claude --layer machine`.
A write from another machine is accepted unchecked here.
The entry's `account` is stored, validated and merged by this change, and nothing yet reads it when a worktree is made or launched.
A check at worktree creation on the owner machine is not part of this change.

Why: on one machine some hubs may use only the team account and must have no way to reach another,
while other hubs register several.
Weights are retired, and a number's registration is per machine.

## Design decisions

- A beam project refuses `account`, naming `lym config beam --set account=<value>`, since a beam's value lives in its `beam.yaml`.
  Setting the beam flag on a project that holds `account` or `run_settings` is refused,
  with the way forward: clear them with `lym board upsert`, make the beam, then set them in `beam.yaml`.
- `run_settings` and a run profile's settings refuse `beam.account`, naming the `account` field, so an entry holds its account in one place.
- A change of `account` is no scope change under the run lock, and the replay merge keeps it beside `profile`.
  A change on an entry whose run is at or past Worktree-Create returns a notice that the worktree keeps its account
  and that `lym claude account set` moves it.
- The account file's `worktrees` map keeps its type, and unknown keys stay.
- `shuttleengine.RunDirRoot` exports the run-directory root so the transcript search can read each kept run's `account.json`.
- `AccountKeeper` gains `CheckAccountNumber`, which the board verbs call on the owner machine.
  Claude specifics stay under `claudeengine`.

## To check by hand

- On a machine whose file still holds `accounts` or `account_pins`, run a launch and confirm the warning names the right `--unset` command,
  and that `lym config claude --layer machine --unset` clears it.
- On darwin, the login check is that the account directory exists; it was not run there.

## Merge danger

**Door:** one-way
**Blast radius:** board
