# Decide on the findings of the second lyt trial

`area-trial-lyt-6ae2d1-decisions` · Note · feature

Depends on: [`area-trial-lyt-steps-4-7`](design-area-trial-lyt-steps-4-7.md)

The report of the second `lyt` trial is `docs/research/area-trial-lyt-steps-4-7.md`.
Steps 4 and 6 are green, step 5 is red and step 7 was not run.

Findings that ask for a decision:

- With tenting on, a hub cannot restart its orch: the prime start under tenter is refused.
- A run cut by the restart was not taken up again while the orch was down.
- Creel counts every strand of a tenting hub as tented, the unconfined orch included, so its cross-hub mail is dropped.
- The cross-hub refusal's way forward (relaunch the receiving orch under tenter) cannot work in the prime.
- A config write blocked about ten minutes on the records push lock while the board pusher waited out a network failure.
- A tented agent's gate call on `./services/api` ran no test on a tier with `dir: services/api`; cause not established.
- Every shell command of a tented session prints `~/.bashrc: Permission denied`.

Already filed: `tenter-check-timeout` and `account-ledger-lock-order`.
