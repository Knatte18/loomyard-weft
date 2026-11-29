---
dispositions:
  - id: F49
    disposition: fixed
  - id: F50
    disposition: fixed
  - id: F51
    disposition: fixed
  - id: F52
    disposition: fixed-differently
    reason: "Parts (1) to (3) are made as proposed. Part (4) is replaced by the parent decision recorded this round (Septim recordings for D9, D11 and the stand-ins): it gives the 9p line and wsl.conf and says no drvfs recording is needed while D19 keeps automount off. So no drvfs line is recorded with automount on, and D9's drive-mount refusal is stated as untested. The D9 criterion drops its drvfs row. Its missing-wsl.conf and no-swap cases come from Neve's own files: a missing file, and /proc/swaps cut to its header line. The request the parent must make to the operator is in Open risks, and the root apt-get recordings are the only thing still asked for."
---

# Round 4 fixer-report

## Changes

All edits are in `_lym/discussion/decision-record.md` unless named otherwise.

- **F49** (fixed): D11 now lists the exempt types in full.
  The remount pass skips three kinds of entry: one at or below `/proc`, one at or below a masked path, and any entry that a later entry covers at its own mount point or a parent directory.
  The order behind the last rule holds for the runner's own mounts; for copied mounts it is marked unverified.
  The Evidence adds the review's Neve reproduction: `binfmt_misc` and `autofs` at `/proc/sys/fs/binfmt_misc`, where the remount exits 32.
  The D11 criterion adds that the runner starts while the old `/proc` holds a submount, and fails, naming the precondition, when the host lists no such submount.
- **F50** (fixed): the seccomp filter keeps `RLIMIT_CORE` at 1.
  A `setrlimit` call, or a `prlimit64` call with a new limit and no old-limit pointer, gets errno 0, so the call returns 0 and does not run.
  A `prlimit64` call that also asks for the old limit gets `EPERM`.
  The Bound, the seccomp(2) Evidence, the D11 criterion ("still reads 1 after a command sets it to 0 and exits 0") and the support-log ledger line follow.
  `support-log.md`'s Rejected alternatives gains `EPERM` for every call.
- **F51** (fixed): the `PATTERN-gate-farm` text is the proposed one, 277 characters by `wc -m`.
- **F52** (fixed differently, reason in the frontmatter):
  - The non-root server runs in an unprivileged user and mount namespace, whether started directly or through the start script, and mounts the RAM root's tmpfs for real.
    The RAM root seam and its mount-table recording are gone, and Rejected alternatives records why.
  - The record names a helper process that keeps the namespace alive across a killed server for the D10 case.
    It also names a fallback for when the nested user namespace is refused.
  - The mount and swap contract test checks the fields the reader reads, never equal entries.
  - `apt-get update` is contract-tested unprivileged with redirected directories and a `file:` source.
  - Open risks gives the commands, order, lock holders, capture form and path for the operator's root recordings: update, held-lock and install.
    It also asks for `cat /etc/wsl.conf` so that recording holds the file's own lines.
    An Auto-mode assumption says an implementation run asks its parent for them when they are missing.
- **Parent decision, Septim recordings**: the D11 seccomp Evidence is settled from the operator's `Seccomp` lines, and the Constraints and the D9 and Stand-ins criteria use the recorded `9p` line and `wsl.conf`.
- **Parent decision, Ubuntu 26.04**: the release is updated in the D2 Evidence, the D8 Evidence and Rationale, the Open risks and `support-log.md`'s Rejected alternatives.
  The D8 rationale for never shipping gcc, git or tmux no longer depends on Neve's release being newer.

`lym loom validate-discussion` passed after the review's edits and again after the self-check's and the Ubuntu 26.04 decision's edits.

## Self-check

- fix-consistency, MEDIUM, and fix-proposal, MEDIUM, and fix-way-forward, MEDIUM (merged): the start-script tests started a server outside any user namespace, so its tmpfs mount failed. Fixed: every non-root server starts in the namespace, directly or through the start script.
- fix-consistency, LOW, the support-log crash-dump ledger line was stale: fixed.
- fix-claims, MEDIUM, `/proc/mounts` order stated as fact: fixed. The order holds for the runner's own mounts and is marked unverified for copied ones.
- fix-claims, LOW, and fix-proposal, MEDIUM (merged): nobody recorded the plain update answer. Fixed: it is the first recording in Open risks.
- fix-proposal, MEDIUM, and fix-way-forward, MEDIUM (merged): the killed-server D10 case lost its tmpfs with its namespace. Fixed: a helper process holds the namespace, and both servers start as its children.
- fix-proposal, LOW, a `prlimit64` call that asks for the old limit would read an unwritten buffer: fixed (`EPERM` for that call).
- fix-proposal, LOW, the swap check compares nothing on a host with no swap: fixed (stated that such a host checks the header line alone).
- fix-proposal, LOW, the submount criterion passes vacuously without a submount: fixed (the test fails, naming the precondition).
- fix-way-forward, MEDIUM, no way to move recordings off Septim: fixed (the operator pastes each file to the parent, as for the added Septim entry).
- fix-way-forward, MEDIUM, the prompt-held lock was unreliable and had no fallback: fixed. `Pre-Invoke` `sleep` hooks hold the locks, an answer that names no held lock does not count, and without one the held-lock retry is left to the D21 trial.
- fix-way-forward, MEDIUM, a refused nested user namespace stopped the run with nowhere to go: fixed. The runner falls back to making D11's namespaces in the server's user namespace, and the implementation run reports this to its parent.
- fix-way-forward, LOW, the Septim `wsl.conf` recording was flattened and had no version: fixed. `cat /etc/wsl.conf` is part of the requested capture, and the Ubuntu 26.04 decision gives the release and kernel.

## Disputed

None.

## Deferred

- The operator's root `apt-get` recordings are not made; only the operator can make them on Septim.
  This fixer's role sends no request to another session, so the parent should ask the operator for them before the implementation run, as Open risks says.

## Rulings

None. The two parent decisions recorded this round settle no `decision`-class finding; the changes above carry them out.
