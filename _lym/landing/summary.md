# Pick auto accounts per session; hold dobby starts without account room

Under `auto`, a worktree used to keep the Claude account it picked while its letter still mapped to that registered account,
even one a usage limit blocked.
Now each fresh session picks its account at launch by the usage forecast,
so the next session can leave an account that is over its pace before a usage limit hits.
Dobby also starts a task's run only while an account admits it,
because a run that stops halfway on a spent window costs more than one that never started.

## Per-session pick

- Every fresh launch of an `auto` worktree picks anew among the accounts the hub's letters map to,
  or among every registered account for an engine told no worktree.
- A worktree's creation only checks that its account setting resolves, and picks nothing.
  `AccountKeeper.PickAccount` is replaced by `CheckAccount`.
- The account row records the latest pick, and an unpinned row decides no fresh launch's account.
- A resume stays on the account recorded in the run directory of its session.
  `Spec.ResumeRunDir` names that directory, and `CheckResume` and `CarryTranscript` take it.
  The PR-Review and sampler session records gain `run_dir` so their resumes can name it.
- A resume whose record names `default` or an unregistered account resolves an account afresh and carries the transcript there.
  A resume that no record decides picks as for a session of no known kind and model,
  so the transcript lookup and the launch weigh the same inputs.
- The usage-limit switch decides `auto` from the resolved setting, pin included, not from the row's value.
  It moves the run to the first other unblocked, logged-in account of the forecast order,
  rewrites the run directory's account record and updates the row.
  It no longer reuses an account that the row already moved to.

## Admission before a start

- `AccountKeeper.ReserveAccount` judges the candidates and writes the reservation under one hold of the session ledger's lock,
  so reservations from every hub on the machine count against each other.
- Dobby asks for it after every other hold has let a task through.
  A refusal leaves the task waiting with no backoff, and `lym batten overview` shows `account room on <account>`
  with the forecast.
  An error from the call is a refused start with a backoff.
  An engine without the account capability admits every start.
- A reservation names its hub and worktree rather than being handed to the run by id.
  The worktree's next fresh run launch takes it and uses its id as the status line's `--launch` id.
  It runs on the reserved account while the setting is `auto` and that account is logged in and not blocked;
  a launch that settles on another account releases the reservation.
- The reservation is dropped by the launch's first status line call that carries activity, or lapses after ten minutes.
- Dobby reserves with no session kind or model, so the admission rates by the account's own measurements.
  The launch that takes the reservation writes its kind and model onto it.
- Only dobby's run starts are held.
  Hand `lym batten run` passes, operator sessions and a running run's later launches are not:
  with no account admitting, such a fresh `auto` launch still goes ahead on the account the order falls back to.
  Reservations do not cross machines.

The account passages in `docs/overview.md`, the beam template's `account` comment
and the `claudeengine` package doc are updated to match,
and views now name the account a fresh `auto` session would take rather than a new worktree's.
In `docs/reference/claude-accounts.md` only the view lines follow that wording.
Its passages on a launch keeping or checking the row, on when a reservation lapses
and on the row deciding the usage-limit switch still need updating.

## To check by hand

- A later launch that no account admits, `claudeengine/accountrow.go` (`pickRow`):
  one requirement is that it is not started, but waits for account room and is named as waiting in the overview,
  rather than starting onto a limit.
  The code starts it on the fallback account, following the competing rule that a forecast never stops a run.
  Decide which holds.
- Resume without a usable run directory, `claudeengine/accountenv.go` (`resolveLaunchAccount`):
  the transcript carry and the launch both pick for no known kind.
  Confirm they land on one account for an orch resume and for a record without `run_dir`.
  A usage reading or ledger write by another session between the carry and the launch can still change the pick.
- Dobby's reservation carries no kind or model, `battencli/accountpick.go` (`AdmitTaskStart`):
  the intended behavior is a reservation rated by the kind and model of the run's first row.
  Nothing reads those before a run starts.
  Decide whether the weaker admission is acceptable.
- Reservation removal, `claudeengine/sessionledger.go` (`recordLaunch`):
  the intended behavior is removal at the launch's first status line call,
  while the code removes it only at the first call that carries activity.
- No test drives `AdmitTaskStart` against a real engine; the dobby tests fake the admission.
  A live check is to start a released task with the accounts over the pacing target and see it wait in the overview,
  then see it start once a reading frees room and the reservation leave the ledger.

## Merge danger

**Door:** one-way
**Blast radius:** runs
