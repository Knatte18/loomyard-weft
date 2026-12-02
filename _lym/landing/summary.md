# Pick auto accounts per session; start a run only while one admits it

A run's next session now leaves an account that is over its pace before the limit hits.
Dobby holds a task's start until an account can carry the run's first session.

## What changes

- **Per-session pick** (`claudeengine/accountrow.go`, `accountenv.go`).
  Every fresh launch of an `auto` worktree picks anew from the forecast order; the row no longer keeps an earlier pick's account.
  A pinned task row still decides at launch.
- **Admission and reservation** (`claudeengine/accountreserve.go`, `shuttleengine.AccountKeeper.ReserveAccount`).
  Under one hold of the session ledger's lock, the task worktree's setting is resolved.
  Under `auto` the candidates are ordered as the pick orders them, and under a letter the one account is.
  The first candidate with a login is judged.
  An admitting account gets a reservation `{account, kind, model, at, hub, worktree}`, which replaces the worktree's earlier untaken one.
  A refusal writes nothing and returns the account, its forecast text (`5h 92%, 7d 60%`) and the reason.
- **First launch takes the reservation** (`claudeengine/accountenv.go`, `claudeengine.go`).
  A fresh `Prepare` in the worktree takes an open, untaken reservation of its worktree.
  It marks the reservation taken, renews it and sets the launch's own kind and model on it.
  Under `auto` it runs on the reserved account while that account is still a logged-in, unblocked hub candidate.
  The status line then carries the reservation's id as `--launch`, so the launch's first status line call with activity removes it.
  A launch that runs elsewhere releases the reservation.
- **Dobby** (`dobbyengine/starts.go`, `state.go`, `view.go`).
  `Deps.AdmitStart` is asked right before a task's first pass, after every other hold.
  A refusal records `AccountWait` in the start record with no backoff, logs once per episode and goes on to the next task.
  The next tick asks again, and an admission clears it; a seam error is a refused start with its backoff.
  `WaitingTask.AccountWait` keeps the task from reading ready, and `lym batten overview` shows `waits on account room on A [1], forecast …`.
  `battencli.AdmitTaskStart` wires the seam through the task's account lookup.
  It admits every start when no engine has the account capability.
- **Resume** (`claudeengine/resume.go`, `shuttleengine.Spec.ResumeRunDir`).
  `CarryTranscript` and `CheckResume` take the run directory whose record names the account the session ran under.
  The account relaunch and the re-prompt relaunch pass the run's own directory, and the crash resume passes the predecessor's.
  A record naming a registered number keeps the resume there.
  A record naming `default` or an unregistered number is resolved afresh and written back before the transcript is carried, so `Prepare` reads the same account.
- **Usage-limit switch** (`claudeengine/accountswitch.go`).
  The switch decides `auto` from the resolved setting, not the row's value.
  Under `auto` it takes the first unblocked logged-in candidate other than the limited account, with no fallback.
  It rewrites the run directory's record and writes only the row's letter and number.
  Under a letter, or with no other candidate, it waits for the reset as before.
- **Worktree creation** (`battencli.CheckWorktreeAccount`, `AccountKeeper.CheckAccount`, replacing `PickAccount`).
  Creation refuses a setting that resolves to no runnable account and writes no row.
  A fresh create still drops a row a former worktree of the slug left.
- Docs: `claudeengine/doc.go`, the dobby template's `account` comment and `docs/overview.md`'s account passage describe letters,
  `auto` per fresh session, `beam.task_account`, the pacing keys, the admission and the resume.

## Design decisions

- The candidate order is the weighted forecast order already in place (`pickorder.go`), not a separate seven-day-reset-first rule.
  Its `weekly_spend` factor already ranks the earliest weekly reset first, and keeping one order keeps its weights tunable from config.
- The reservation reaches the first launch through the session ledger, keyed by the hub's account directory and the worktree name,
  rather than through every layer between dobby and the launch.
  The reservation's id still becomes that launch's `--launch` id.
- Dobby reserves with no kind or model, so the admission rates the session by the account's own measurements.
  The launch that takes the reservation sets its own kind and model on it.
- A reservation is still removed by the first status line call that carries the launch's activity, not by the first call of any kind.
  A launch with no activity yet does not count as active, and removing the reservation earlier would leave its session out of the burn.
- A resume whose spec names no run directory, such as a session started outside a shed run, resolves its account afresh as before.
- `ReserveAccount` judges the forecast without the worktree's own untaken reservation, so a repeat reservation does not count its predecessor.

## To check by hand

- None of the new or changed tests ran in this change; the next verify runs them.
- Run a task under `auto` on a machine with two registered accounts.
  Confirm that `lym claude account show --explain` lists the reservation's pick,
  that the run's first session's status line carries the reservation id,
  and that `lym batten overview` names a task held for account room.
- Resume a run started before the account letters, whose `account.json` names `default`, and confirm the transcript is carried to the account it now resolves to.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
