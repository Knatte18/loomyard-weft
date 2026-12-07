# Push a paused run's commits and say why a push stays owed

A paused run could keep committing while its pusher stayed down, so the commits never reached origin.
The owed-push summary gave a reason only for a refused push or a gone worktree,
and `lym loom pusher --push-now` exited without a word.
A pause of a run stops its agents, not the safety copy of its work.

- **A paused run is still pushed.**
  A pair's pusher now yields only to a hub pause or a Bolt hold of its run.
- **A declined push says why.**
  The pusher logs the reason and prints it in a `declined` field; a stop of the pre-push check is printed as an error.
  The pusher and its start write the reason into the target's push-ledger entry, and each failed attempt records its failure.
- **The owed-push summary explains each branch.**
  This summary is the notice sent to the orchestrator once pushes have been owed past a threshold.
  Each owed line gives when the push became owed, how long ago, and the recorded reason or last failure, if any.
  A branch that diverged, and so paused its run, is listed with the check's reason.
  The closing sentence says retries are automatic only when every owed branch is retried.
- **`git commit --amend` is refused in every session the shell guard covers.**
  A writer amended an already pushed commit, the branch diverged from origin, and the pusher paused the run.

## Design decisions

- The pusher's pre-push check now runs under a pause of the run too, so a diverged or origin-ended branch still stops the push.
  The check at the other commits and pushes is still skipped under a pause.
- A stop of that check on an already paused run adds no second pause, and its notice says "already paused".
- A stop of the check is stored as `check_stop` in the ledger.
  While a pause of the run stands, it holds the next pusher start until the resume, so a diverged branch is not retried.
- The amend deny refuses every amend, since a static pattern cannot tell a pushed commit from an unpushed one.
  It has no config key.
  It is a guardrail only: a script file, a git alias, `eval` or a flag spelled through a variable gets past it.
  It also falsely denies `--amend` as the unquoted value of another flag.
- The push ledger gains the `declined`, `check_stop` and `last_failure` fields.
- The summary's threshold and its one notice per owed period are unchanged.
  A branch whose reason changes after that notice is not announced again by the summary.

## Merge danger

**Door:** one-way
**Blast radius:** hub

The door is one-way because commits of paused runs are now pushed to origin, and a revert does not take them back.
