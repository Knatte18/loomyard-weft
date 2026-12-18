# Reply

## Fixed

- `PATTERN.md` headroom line: the overview was over its byte cap, so no test ran.
  I left the declared `PATTERN-autonomy-table` line as written and cut bytes from two unrelated entries without changing their meaning:
  - `PATTERN-cli-cobra`: dropped the redundant " (new)" after `lym farm`.
  - `PATTERN-bolt-squash`: "not owned elsewhere" became "unowned".
- The overview is now 15557 bytes. The first cut alone left it at 15569, still over the 15564 line.
  Both fixes are committed, and the worktree is clean.

## Left, not mine

With the headroom cleared, `lym gate test --gate darn-write` ran tier1 for the first time.
It failed 9 of 9488 tests. Tier0 vet passed.
The failures I saw are in `internal/loomcli`, in `TestPRReviewGateFailureMail` subtests.
Each fails with `tmuxrec: recording session-start-stop holds no answer to tmux list-windows -t =pr-session ...`.
The `status-format` tmux call now carries an autonomy toggle, so the recording seems out of step with it.
These failures are not in the report, and my edits touch only overview text, so they didn't cause them.
I did not chase them. The full list is in the tier1 log at `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T082252Z-tier1-286786.log`.
The tmux recording probably needs re-recording or extending for the new call, which is the darn writer's or a card's work.
