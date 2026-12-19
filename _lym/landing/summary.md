# Research: peer machines live trial on Neve and Septim

Adds `docs/research/peer-machines-live-trial.md` and its entry in the research index's gate section.
The report records the first run of the peer-machines code on two real machines:
Neve, a native Kubuntu laptop, sends a gate tier run to Septim, which runs under WSL2.
It covers `lym peer start` on each machine, approval both ways, one tier 1 `--host farm` call and a revoke.

Results:

- `lym gate test --host farm --tier tier1 --no-carry ./internal/agentname` ran on `farm:septim` and passed 47 of 47, exit 0, in 1.5 s of wall after a 1.3 s wait.
- The peer link came up over SSH with mail on both sides.
- An approve that names no hub is accepted silently.
  The gate call that follows is refused, and only that refusal names the missing hub.
- Neither approve asked for a pairing code.
- On native Linux, the own-user farm server's start probe fails two WSL-only checks: `/proc/swaps` and `/etc/wsl.conf`.
- There is no `lym version` verb, so the WSL2 check used `uname -r` and `lym machine`.
- After the revoke on Septim, the next `--host farm` call was refused for a release deploy to Septim, not for the revoke.
  A revoke's own refusal is still unproved on real machines.

Design decisions:

- The report is a new study at `status: open`, with each fault named as open in its outcome.
- The subordinate ids and the own-user tmpfs and home mask were not exercised.
  Septim serves in farm-user mode, and Neve's own-user server stopped at its start probe.
  The report says so instead of claiming them proved.
- OSL46, the planned second sender, was not tried, since the trial covered one pair of machines.

To check by hand: the operator's `lym peer` output quoted in steps 1, 2 and 4 was relayed by mail, not captured by the session that wrote the report.

## Merge danger

**Door:** two-way
**Blast radius:** docs
