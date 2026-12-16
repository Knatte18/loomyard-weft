# Decide on the findings of the second lyt trial

`area-trial-lyt-6ae2d1-decisions` · Note · feature

The report of the second `lyt` trial is `docs/research/area-trial-lyt-steps-4-7.md`.
Steps 4 and 6 are green, step 5 is red and step 7 was not run.

Every finding of the report is either fixed on main or filed as a task.

Fixed:

- The tenter start check's 30 s limit and its misleading error (8d642e8b5).
- The lock order of the account ledger and account file (534f80fae).
- Creel counting every strand of a tenting hub as tented, the unconfined orch included,
  and the cross-hub refusal naming a way forward that cannot work in the prime (102fecdc8).

Filed as tasks:

- The orch of a tenting hub is refused a restart: `tented-orch-restart-refused`.
- A run cut by the restart was not taken up again while the orch was down: `restart-cut-run-not-resumed`.
- A config write blocked on the records push lock: `config-write-push-lock-wait`.
- A tented agent's gate call on `./services/api` ran no test: `tented-gate-subdir-no-test`.
- Every shell command of a tented session prints `~/.bashrc: Permission denied`: `tent-bashrc-denied`.
