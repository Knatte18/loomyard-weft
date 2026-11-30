# A landing commit was reset off main 18 s after it was made

`landing-commit-reset-off-main` · Note · bug, fabric, batten

## Seen (2026-11-30)

Run `webster-batch-budget-gate-record` landed `05c5135c2` on the prime's `main` at 12:28:37 (+01:00), on top of `7efadd1be`.
At 12:28:55 the prime's reflog shows `reset: moving to 7efadd1be`, which removed it.
Fabric then mailed the orch that the push of `main` failed (held_back) because the landing commit was removed from the parent, while the run went on to Friction-Reflect as if it had landed.
Other runs were at Finalize then (`tmuxrec-leftover-reedcli-procs`, `darn-asks-parent-deferred-428132`); which process ran the reset is not established.
The orch restored it by hand: `git merge --ff-only 05c5135c2` in the prime and `git push origin main`.

## Idea

Find which landing or reconcile step resets the parent branch while another run's landing commit sits on it unpushed, and make it keep commits it did not make.
Until then a run can report landed while its commit is gone from `main`.
