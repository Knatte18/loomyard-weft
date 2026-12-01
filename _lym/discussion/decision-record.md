## Goal

A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait

Takes: account-rows-at-launch's SwitchAccount, which answers false for a fixed row; the run loop's injectable clock (run.clock, wait.go) and UsageLimit.ResetsAt from the engine's ActivityReader (internal/shuttleengine/activity.go); usageLimitFallback (claudeengine/accountswitch.go), which the wait may take through the engine seam or move into shuttleengine; the tackler's extendDeadlineByPausedTime and its PausedWithin wiring (loomcli/drivewiring.go, battencli/drive.go); dobby-tick-judges-all-runs' rework of the dobby tick that settles describe and tidy.
Delivers: D9's run wait and its callers: at both sites that take a false switch, switchAccountAtLimit (which hands the limit to retryAPIError) and switchAtLoadLimit (which leaves it to the load hold), the turn end is held without counting or re-sending until the limit's stated reset or usageLimitFallback after it, never later than seven days after the limit was read, and then re-sent once; another limit starts another wait; the run's deadline does not end it, a stop or pause does; the run records each wait where its caller reads it, as the pause record does; sheddriver's tackler (beside extendDeadlineByPausedTime, the marker check on re-entry included), shedarbiter's call, dobbyengine's describe and tidy strands and gatefixer's await extend their own deadlines by the recorded wait before every deadline check; the orch watcher keeps its own wait.
Exports: The recorded usage-limit wait of a run, read as a duration within an interval beside the pause record's paused time.

## Scope

The part changes these packages:

- internal/shuttleengine (about 450 changed lines)
- internal/shuttleengine/claudeengine (about 20 changed lines)
- internal/sheddriver (about 150 changed lines)
- internal/shedarbiter (about 150 changed lines)
- internal/dobbyengine (about 220 changed lines)
- internal/gatefixer (about 120 changed lines)
- internal/loomcli (about 30 changed lines)
- internal/battencli (about 30 changed lines)

## Decisions

### D9 — A fixed account waits; only `auto` switches

Decision:
`claudeengine.Claude.SwitchAccount` records the block on the launched account as today, for every account.
It switches only a worktree whose row says `auto`, to D8's pick excluding the launched account, with no fallback;
it rewrites the row's account, keeps `auto`, and the run relaunches as today.
A worktree whose row is fixed, or missing, or `auto` with no candidate left, does not switch and waits.
In a run, the wait holds the usage-limited turn end without counting or re-sending it as an API error until the limit's reset,
or `usageLimitFallback` after it when the limit states none,
and then re-sends the turn once; another limit starts another wait.
The start path waits too: a usage-limited skill-load turn whose switch answers false is held without counting until the same capped reset,
and then the load turn is sent again (`internal/shuttleengine/accountrelaunch.go`, `switchAtLoadLimit`; `internal/shuttleengine/loadturn.go`).
The run's deadline does not end it during the wait.
The run records each usage-limit wait where its caller can read it, as the hub's pause record gives the tackler its paused time.
A caller that bounds a run by a deadline of its own extends that deadline by the usage-limit wait,
as sheddriver's tackler already extends it by paused time (`internal/sheddriver/tackler.go`, `concludeWait`, `extendDeadlineByPausedTime`),
and does so before every check that stops the strand on its deadline, the tackler's marker check on re-entry included.
The callers that bound a shuttle run so are sheddriver's tackler, shedarbiter's arbiter, dobby's describe and tidy strands, and the gate fixer's await
(`internal/sheddriver/tackler.go`, `internal/shedarbiter/call.go`, `internal/dobbyengine/describe.go`, `internal/dobbyengine/tidy.go`, `internal/gatefixer/await.go`).
Bound: the wait ends at the limit's stated reset or `usageLimitFallback` after the limit, whichever applies,
but never later than the longest window's length, seven days, after the limit was read;
a stop or pause of the run still ends it.
The wait applies that cap itself, since the stated reset is parsed with no cap and a dated clause may resolve into the next year (`internal/shuttleengine/claudeengine/usagelimit.go`, `usageLimitResetsAt`).
The orch watcher keeps its own usage-limit wait.
A fixed row changes only through two deliberate setting changes:
D6's resolution of a changed project value, which the operator, the hub orch or a beam's orch within its beam makes, and D10's `set`.
Limit handling, retry and fallback never change it.

Rationale: the operator ruled a fixed account a hard rule that waits for its reset, since a project's data may be bound to one account;
today a run whose limit gets no switch re-sends the turn as an API error after a 30-second backoff and ends as `OutcomeAPIError` once its retries are spent
(`internal/shuttleengine/apierrorretry.go`, `retryAPIError`), so the wait is new.

### Added after Discussion (parent, 2026-12-01): Accounts are registered per hub

Decision: The accounts a hub may use are the numbers registered for that hub, in its claude.accounts on the machine layer. auto picks only among the hub's registered accounts, all of them. An entry naming a number the hub has not registered is refused at the board write where the hub is known, and at worktree creation at the latest; it never runs under that account.

Rationale: Operator: on one machine some hubs may use only the team account, account 1, and must have no way to reach account 2, while other hubs register both.

### Added after Discussion (parent, 2026-12-01): Every session shows the account line

Decision: Every Claude session lym launches gets the account status line, whatever account it runs under: a session on default shows 'default: [5h: x%] [7d: y%]' too, also in a hub that registers no accounts at all, and its usage reading is recorded as default's.

Rationale: Operator: the line must always show. Today lym adds it only for a session on a registered account, so a hub with no claude.accounts shows nothing.

### Added after Discussion (parent, 2026-12-01): Old account keys read as absent with a warning

Decision: After this lands, a machine file that still holds the retired claude keys (the old accounts list with names and weights, account_pins) does not refuse a Claude launch: the claude engine reads those keys as absent, launches as if no account were set beyond what the new keys give, and logs a warning naming the exact lym config claude --layer machine --unset command for the retired keys that file holds. Settles F16.

Rationale: A refused launch on every machine until the operator rewrites each machine file would stop the orchs and every run right after a deploy, on Neve and on other machines alike; a warning keeps lym running and still names the way forward.

### Added after Discussion (parent, 2026-12-01): A worktree's account is machine-local and resolved anew on takeover

Decision: Which account runs a worktree is machine-local state and never travels with the hub. When a machine takes a worktree over, it resolves the account again from the entry's value on that machine: auto picks anew among that machine's registered accounts, and a fixed number resolves through that machine's registration of the number. Whether a number names the same login on every machine is out of this task's scope.

Rationale: Operator: the account that runs a worktree belongs to the machine; a worktree started on auto is picked by auto again on the machine that takes it over. How a number on the board maps across machines is not decided yet and is filed as a note.

### Added after Discussion (parent, 2026-12-01): A gate fixer records its usage-limit wait through Runner.HoldAtUsageLimit

Decision: shuttleengine exports Runner.HoldAtUsageLimit(guid, turnEnd) for a run no shuttle Wait awaits: it asks the engine's account switch once per turn end; when the switch answers false it records the capped wait in the run record, reports waiting until the reset and then re-sends the turn once. gatefixer.Await calls it on a usage-limited newest turn end before classifying the fixer dead, and extends its timeout by the recorded wait. A switch that answers true keeps today's behaviour: the fixer ends and a replacement launches under the new account.

Rationale: The record has gatefixer.Await extend its deadline by the recorded wait, but a fixer started with Runner.Start never passes a shuttle Wait, so nothing records one; this is the narrowest seam that records it without changing how fixers start.

## Constraints

- `PATTERN-config-layers`: per-task settings are read only through `dobbyengine`'s one lookup; D2 changes the chain it walks, and its `## PATTERN changes` bullet records that.
  The rule "No board field carries a per-task beam setting" is replaced by D1 and D2.
- `PATTERN-config-layers`: the machine layer is never reconciled, so D4's retired keys stay until the operator's `--unset`, and until then they read as absent with a warning.
- `PATTERN-tolerant-records`: the entry record and the account file keep unknown keys; D5's rows take a new key rather than changing the type of `worktrees`.
- `PATTERN-refusal-way-forward`: every refusal D1, D2, D5, D6 and D10 add names its way forward, and a test reaches it;
  that includes the refusal of a number the hub has not registered, in D1's `upsert` and `promote --account`, D5's resolution and D10's `set`, each naming `lym config claude --layer machine`.
- `PATTERN-owner-machine`: a run and its worktree live on the entry's owner machine, so the numbers a run resolves are that machine's.
- `PATTERN-shuttle-provider-seam`: Claude specifics, the directories, `CLAUDE_CONFIG_DIR` and the status line, stay under `internal/shuttleengine/claudeengine`; D9's wait in a run lives in `shuttleengine`'s run loop behind the engine's switch answer.

## Auto-mode assumptions

- D1: a top-level field, with `run_settings` refusing `beam.account`.
- D4: the map from number to windows takes the new key `registered_accounts`, so the old `accounts` can be a retired key.
- D5 and D6: a task resolves once, at creation; orch and beam sessions resolve at each launch.
- D7: the status line records `default` too.
- D11: the README shows own values only.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-3-review.md; fixer report: _lym/reviews/code/round-3-fixer-report.md.
  - failed-record-write-splits-memory-and-disk-waits (class design, severity MEDIUM, open in rounds 1, 2, 3)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D9: a `tier0` `shuttleengine` test with a fake clock pins that a run on a fixed account at a usage limit neither counts nor re-sends the turn before the reset, re-sends it once after the reset, and does not end as `OutcomeAPIError`;
  that a limit whose stated reset is a year out re-sends the turn seven days after the limit;
  that a fixed-account run whose load turn ends on a usage limit is neither counted nor failed before the reset, and is sent again after it;
  that a run whose deadline passes during the wait does not end;
  and that a stop during the wait ends the run.
- D9: `tier0` tests in `sheddriver`, `shedarbiter`, `dobbyengine` and `gatefixer` pin that a tackler, an arbiter, a describe or tidy strand, and a gate fixer whose run waits on a fixed account's usage limit past its own deadline is neither stopped nor handed back before the reset, in the wait, on a re-entry or at a later tick.
