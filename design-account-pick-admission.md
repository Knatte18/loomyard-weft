# Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session

`account-pick-admission` · Task · feature, claude, shuttle, dobby, batten, docs

Decision record: [Sketch](decision-account-pick-admission.md)

Depends on: [`account-forecast`](design-account-forecast.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-forecast's admit check, candidate order, reservation record and account overview, account-task-account's pin and lookup, and account-letters' pick record
Delivers: D10 whole: the capability's admit-and-reserve in one hold of the ledger's lock; dobby's start pass asks it before a task's run and leaves a refused task waiting; the overview names it as waiting for account room with the account and forecast; the reservation id reaches the run's first launch as its --launch id, which renews it, and the first status line call removes it; an engine without the capability is always admitted. D9's remaining steps: every fresh launch of an auto worktree picks anew over the hub's letters, or every registered number for an engine told no worktree; a run's first launch takes the reserved account while the reservation is open and the account is still a candidate; a resume stays on the account its run directory records, which the transcript lookup and transcript copy read; a resume recorded on default or an unregistered number relaunches on a freshly resolved account carrying the transcript; the usage-limit relaunch decides auto from the resolved setting; a launch writes only the row's pick record; a worktree's creation checks its setting resolves and picks nothing. The closing sweep of the account docs: claudeengine's doc.go, the beam and claude templates' comments and docs/overview.md's account passage
Exports: the relaunch on a freshly resolved account, which account-orch uses for the orch

The part changes these packages:

- internal/shuttleengine/claudeengine (about 850 changed lines)
- internal/shuttleengine (about 480 changed lines)
- internal/dobbyengine (about 310 changed lines)
- internal/battencli (about 140 changed lines)
- internal/battenshed (about 60 changed lines)
- docs/overview.md (about 40 changed lines)

## Operator decision (2026-12-02)

Hitting an account's limit costs a cold cache on the switch: a resumed Plan-Writer with 400k tokens of context writes them all again.
So the pick avoids the limit while another account has room:

- Every fresh launch of an auto worktree, not only a run's first, is weighed with the admit check for its kind and model:
  an account whose forecast with this launch would reach its limit before its reset is not picked while another account admits it.
- When no account admits a launch, it is not started:
  a run's first launch leaves the task waiting, as D10 says, and a later launch in a run waits for account room
  the same way, named as waiting for account room in the overview, rather than starting onto a limit.
- A resume stays on its recorded account, as D9 says; the limit switch remains the fallback when a forecast misses.
