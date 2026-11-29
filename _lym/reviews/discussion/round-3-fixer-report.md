---
dispositions:
  - id: F43
    disposition: fixed
  - id: F44
    disposition: fixed-differently
    reason: "The fact was not settled from WSL's source at a named version: no WSL source is on this machine, and the reviewer's readings name no version. D9 now rests on neither reading: it drops the WSLInterop refusal, refuses a start when /etc/wsl.conf lacks [interop] enabled=false, and rests the run's protection on D11's /run mask, the unset WSL_INTEROP and the AF_VSOCK refusal, so the design holds whichever way the fact goes. The readings are recorded in D9's Evidence as unsettled."
  - id: F45
    disposition: fixed
  - id: F46
    disposition: fixed-differently
    reason: "The proposed apt-get -s contract test compared a simulation with recordings of the real update and install, which checks none of those answers (self-check, fix-proposal lens). It now compares only the answer -s shares, a missing package's exit code and named package; the update, install and held-lock answers need root and are compared in the D21 trial. The fix's step to ask the parent for the Septim recordings was not taken, since this fixer's role sends no message to another session but a ruling flag; the record states that the operator records them before the implementation run and that a run finding them missing asks its parent."
  - id: F47
    disposition: fixed
  - id: F48
    disposition: fixed
---

# Round 3 fixer-report

## Changes

All edits are in `_lym/discussion/decision-record.md` unless named otherwise.

- **F43** (fixed): D11 masks `/run` whole, `/mnt/wsl`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`, and names the host daemon sockets the `/run` mask hides.
  It states that the bind remount covers one mount. It then remounts read-only every mount whose type is not a memory or kernel type, plus every path the injected set names, keeping each mount's other flags and skipping mounts hidden under a mask.
  It sets `no_new_privs` and installs a seccomp filter refusing `AF_VSOCK` sockets, `io_uring_setup` and non-native ABIs. A failed mount step or filter ends the runner, and D9's probe runs both.
  The Bound now names what a network namespace leaves open and that a socket file elsewhere on a read-only mount stays connectable.
  The Evidence pins the Neve socket modes, the remount output, the vsock netns post and Neve's seccomp line, with Septim's seccomp unverified.
  The Scope line, the D11 tier1 criterion (no vsock socket, no write to a second disk-backed or injected mount) and the `PATTERN-gate-farm` text (280 characters, at the cap) follow.
- **F44** (fixed differently): D9 refuses a start on `wsl.conf` lacking `[interop] enabled=false`, not on the `WSLInterop` entry, and states that the run's protection rests on D11. Its Evidence records the unsettled readings.
  D19's refusal sentence and the D9 criterion follow. `support-log.md`'s Rejected alternatives gains the binfmt refusal.
- **F45** (fixed): D6 has pair write `0.0.0.0` with the picked port, never a host name or one LAN address, and gains a Bound for the wildcard bind and Evidence for `getent` and `net.Listen`.
  D2's candidates hold no loopback address. They come through one seam that a single-machine test fills with loopback, so the loopback tier1 tests stay reachable.
  A D6 tier0 criterion pins both.
- **F46** (fixed differently): a Constraints bullet names each stand-in's recordings and contract test. A new `Stand-ins:` acceptance criterion carries the tier0 reader test and the two tier1 contract tests.
  The operator's Septim recordings (`drvfs`, `9p`, `wsl.conf`) sit in Constraints and in an Auto-mode assumption. D21 gains the root `apt-get` comparison.
- **F47** (fixed): the D2 tier0 criterion pins the exact target `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>` with no token, digest or candidate.
  The 260-character and 376/280 measurement lines moved to `support-log.md`'s Rejected alternatives.
- **F48** (fixed): D11's logging lines now say that the spawn lines of `gaterun` name the tier alone and that other shared-code lines may name tree paths and test names.
  They also say the server's and runner's own logs stay in the RAM root, while apt and dpkg write their own package logs to disk.

`lym loom validate-discussion` passed after the first set of edits. The self-check edits followed and the check was run again before this report.

## Self-check

- fix-consistency, MEDIUM, D21 lacks the held-lock check the Constraints sentence hands it: fixed (D21 gains the root `apt-get` comparison).
- fix-consistency, MEDIUM, the contract tests are missing from Acceptance criteria: fixed (new `Stand-ins:` criterion).
- fix-consistency, LOW, the non-root mode's definition lacks the bind-mount step: fixed (Constraints sentence added).
- fix-consistency, LOW, no source for a recorded `9p` line: fixed (added to the Septim recordings).
- fix-proposal, BLOCKING, and fix-claims, MEDIUM (merged), mounts hidden under a mask fail the remount: fixed (skip mounts at or below a masked path).
- fix-proposal, MEDIUM, the `apt-get -s` contract test drives another command: fixed differently. It now compares only the missing-package answer `-s` shares, and the root answers go to the D21 trial.
- fix-proposal, LOW, the mount contract test names no compared fields: fixed (a swap entry's presence, each mount's type and source).
- fix-claims, MEDIUM, D21 lacks the held-lock check: duplicate of the first fix-consistency finding, fixed there.
- fix-claims, MEDIUM, the "every log stays in RAM" claim ignores apt and dpkg logs: fixed (the claim now covers the server's and runner's own logs).
- fix-way-forward, MEDIUM, the injected test mount is tmpfs and stays writable by type: fixed (the injected set names paths remounted read-only whatever their type).
- fix-way-forward, MEDIUM, no step obtains the Septim recordings: fixed (an implementation run that finds them missing asks its parent before writing the D9 tests). The request itself is deferred below.
- fix-way-forward, LOW, the seccomp refusal names no way forward: fixed (the cause line names `wsl --update`).
- fix-way-forward, LOW, the remount must keep locked flags: fixed (each mount's other flags are kept).

## Disputed

None.

## Deferred

- F46's request to the parent to have the operator record the `drvfs` and `9p` lines and `wsl.conf` on Septim was not sent. This fixer's role sends no message to another session about the review except a ruling flag.
  The parent should ask the operator for those recordings before the implementation run.

## Rulings

None.
