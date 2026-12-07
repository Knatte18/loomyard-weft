# Push a paused run's commits, say why a push stays owed, refuse amends

A run's background pusher used to stop at any live pause of its run and stay stopped until the resume.
A run paused overnight kept committing, its commits never reached origin, and nothing but the status bar's sync minutes showed it.
The hub's push summary did post after its threshold, but it said "lym retries by itself" for a branch no pusher was trying, and gave no reason.
The pause itself came from the pusher's own pre-push check: the session had amended a commit it had already pushed, so the branch diverged from origin.

## What changes

- **A pause of a run no longer stops its push.** A pair's pusher yields only to a hub pause or a Bolt hold of its run (`runpusher.readPause`).
  Its pre-push check now runs under a pause of the run too (`loomcli.newPusherPrePushCheck`), so a diverged or origin-ended branch still stops the push.
  A stop of that check is written to the push ledger as a check stop; while a pause of the run stands, that stop holds the next start, until the resume.
  A check stop on a run that a pause already covers pauses nothing again.
- **The pusher says why it leaves a push unpushed.** `runpusher.Run` now returns the reason, and logs it.
  It also writes that reason, or the failure that ended it, into the owed target's ledger entry (`Declined`, `CheckStop`).
  Each attempt records its failure (`LastFailure`), cleared by a landed push.
  The start writes a refused push, a hand-over mark or a holding pause the same way, logging only when the reason changes.
  `lym loom pusher` prints the reason in a `declined` field, so a `--push-now` that exits at once, as at a held lock, says why.
- **The push summary names since when and why.** Each owed line gives the time the push became owed and its minutes,
  then why its pusher does not push it: a refused push with its way forward, a gone worktree, the ledger's reason, the last failure, or no attempt yet.
  It says "lym retries by itself" only when every owed branch is retried; otherwise it says the other branches need the step their reason names.
- **`git commit --amend` is refused in every run session.** A new shell-guard row, `amend`, denies it with a new commit as the way forward.
  A static row cannot tell a pushed commit from an unpushed one, so every amend is refused.
  The heredoc patterns move from `internal/shellguard/rows.go` to `heredoc.go` to keep that file under its line ratchet, now 1003.

## Design decisions

- A pause is meant to stop agents, not the copy of their work on origin, so the push goes on.
  The one pause that keeps holding the push is one following a stop of the pre-push check, since that check found the push unsafe.
  The other way, keeping "a pause stops pushes" and refusing commits in a paused worktree, would need a git hook calling lym on every commit; it was not taken.
- A hub pause and a Bolt hold still hold a pair's push, as the board's pusher already yields to a hub pause.
- The check-stop reason is kept in the ledger over a later, plainer reason, such as a hub pause, so the summary keeps naming the underlying cause.

## Tests

- `runpusher`: `TestReadPause_HoldsThePushOnlyOnAHubPauseOrABoltHold` pins that a pause of the run alone holds no push.
  `TestStart` gains rows for a run pause, a check stop under a pause and after the resume, and each recorded reason.
  `TestRun` checks the returned reason and the ledger entry for each stop, and that a serving pusher clears an earlier check stop.
- `loomcli`: the pusher verb's held-lock output, and that the pusher's check runs on a paused pair while the commit's check skips it.
- `dobbyengine`: the summary's owed-since times, reasons and closing sentence.
- `shellguard` and `claudeengine`: denied and allowed `amend` payloads, the installed hook entry and the regenerated settings golden.

## Merge danger

**Door:** two-way
**Blast radius:** pusher
