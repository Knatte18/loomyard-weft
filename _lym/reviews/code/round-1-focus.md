---
round: 1
focus:
  - "internal/runpusher (start.go, run.go): which pauses and holds still stop a push after the change, and can a pusher now push where it must not (hub pause, Bolt hold, hand-over mark, diverged or origin-ended branch)? Can a check stop recorded in the push ledger keep a pusher from starting after its cause is gone, or let one restart in a loop?"
  - "internal/pushledger and the writers of the recorded reason in runpusher and loomcli: is the reason kept current and cleared on success, resume or a new attempt, are concurrent writes safe, and what does an older binary do with the changed record?"
  - "The sync alarm in the decision record's Goal and its added entry: does a notice reach the orch once the hub's sync field passes a threshold, naming each owing target, since when and why, including the diverged-branch pause? Trace the path from internal/dobbyengine/pushsummary.go to its trigger and delivery, changed or not."
  - "internal/loomcli (pusher.go, prepush.go): does every path where the pusher verb declines to push say why in both its output and its log, including --push-now on a paused run, and does the pre-push check behave soundly when run under a pause (repeated pauses or repeated mail)?"
  - "internal/shellguard (amend.go, heredoc.go, rows.go): does the amend deny catch the ordinary spellings of git commit --amend without refusing unrelated commands, and did the heredoc move keep every existing row's behaviour?"
  - "Tests changed in the range, among them settings_test.go with its golden file, filelength_test.go, parentpush_integration_test.go and the runpusher tests: was any assertion or limit loosened without a Loosened-Check trailer?"
  - "_lym/landing/summary.md and pattern/PATTERN-owner-machine.md: does the diff bear out each claim, including the Merge danger door and blast radius?"
---

Seeded from the decision record, the range's file list and its commit messages; no code was reviewed.
