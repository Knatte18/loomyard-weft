---
dispositions:
  - id: F35
    disposition: fixed-differently
    reason: "No shortcut target holds the pairing: a compact loader measured 376 characters, and about 280 at its smallest, against the unverified 260. I asked the parent (#3874), and it ruled (#3875) that one pasted command writes a root-only start script and creates the shortcut with a short fixed target. The command is pasted into PowerShell rather than a WSL window, since D19 turns interop off and a command inside WSL2 cannot create a Windows shortcut; I told the parent so in #3876. The tier0 criterion pins that the target holds no pairing field instead of a length, since the fixed target cannot exceed any limit."
  - id: F36
    disposition: fixed-differently
    reason: "The masks, the Bound rewrite, guiApplications=false and the tier1 criterion are made as proposed. The D9 refusal on a mounted /mnt/wslg is not made: nothing shows guiApplications=false removes that mount, so the refusal could stop every start on a Septim set up as D19 says, while the masks close WSLg's sockets either way. The D21 trial checks the mount instead. The masks are sized at 256 MB each, and the runner remounts / read-only, since /var/crash and the run user's home stay writable on WSL2's disk past the masks."
  - id: F37
    disposition: fixed
  - id: F38
    disposition: fixed
  - id: F39
    disposition: fixed
  - id: F40
    disposition: fixed
  - id: F41
    disposition: fixed-differently
    reason: "noTestNotice is left out of the caller-side readers: it returns empty unless the counter is vstest (internal/gatecli/tierrun.go:704-705), D16 keeps vstest local, and it runs inside the command loop the runner runs. The record's Command is added, since it is built from the rendered commands (internal/gatecli/tierrun.go:216), and the caller now renders against its own worktree and rewrites only the sent copy."
  - id: F42
    disposition: fixed
---

# Round 2 fixer report: decision record

## Changes

All changes are in `_lym/discussion/decision-record.md`, with one question-ledger line in `_lym/discussion/support-log.md`.

- **F35, fixed differently.** I asked the parent (#3874), and it ruled (#3875): one command, pasted once, writes a root-only start script and creates the shortcut.
  - **D2:** `lym gate farm pair` prints a command for a PowerShell window. It pipes the start script into `wsl -d Ubuntu -u root --`, which writes `start-<hub>` (mode 0700) in the install directory. The command then creates a shortcut per hub whose target is `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>`, and runs it once.
  - **Token:** it now sits in the root-only script, not the shortcut.
  - **Evidence:** records the 260-character limit as unverified and the measured loader lengths.
  - **Rationale:** records the parent decision. The PowerShell choice follows from D19's interop setting, and I told the parent so (#3876).
  - **Wording:** the Goal, D6, D7, D11's install-directory list, D19, the Constraints and the D2 criteria are reworded from "snippet" and "target" to the start script.
  - **Criterion:** a new tier0 D2 criterion pins that the target holds no pairing field and the token travels only in the piped script.
- **F36, fixed differently.**
  - **D11 masks:** the runner mounts a 256 MB tmpfs over each path of one named list: `/run/WSL`, `/mnt/wslg`, `/tmp`, `/var/tmp` and `/dev/shm`. The probes' injected set replaces the list.
  - **D11 read-only root:** the runner also bind-remounts `/` read-only in its namespace.
  - **D11 Bound:** now says a network namespace leaves filesystem sockets reachable, and that the masks close them.
  - **D11 Evidence:** marks WSLg's paths as unverified.
  - **D9:** the interop line now points to the masks.
  - **D19:** `guiApplications=false` is added.
  - **D21:** the trial now checks whether `/mnt/wslg` stays mounted.
  - **Criterion:** the D11 tier1 criterion gains the masked-socket, empty-mask and read-only-root cases.
  - **Not made:** the proposed D9 refusal on `/mnt/wslg`, for the reason in the frontmatter.
- **F37, fixed as proposed.**
  - **D11:** `CLONE_NEWNS` goes through `Unshareflags`, so Go marks `/` `MS_REC|MS_PRIVATE` before the runner mounts `/proc`. D9's namespace probe uses the same step.
  - **Evidence:** the `findmnt` output and Go 1.26.8's `syscall/exec_linux.go` lines 466–478.
  - **Constraints:** name the private remount as untested in non-root mode, and a new Review criterion covers it.
- **F38, fixed as proposed.**
  - **D8:** the caller sends its `GOROOT` with links resolved.
  - **Evidence:** `ls -la`, `dpkg -S`, `du -sh`/`du -shL` (77M/264M) and `file -L`.
  - **Rationale:** "self-contained" is replaced with "statically linked, runs once its links are resolved".
  - **Criterion:** the D8 tier1 criterion gains the relative-link `GOROOT`.
- **F39, fixed as proposed.**
  - **D10:** a start that finds a mounted RAM root reuses it, remounts it to set its size, and sweeps inside that one mount.
  - **Refused remount:** a remount the kernel refuses keeps the old size, is logged, and leaves the excess to D13's trims.
  - **Criterion:** the D10 tier1 criterion gains the already-mounted case.
- **F40, fixed as proposed.**
  - **D15 tickets:** every waiter, `PriorityOther` included, holds a ticket, and a rank-0 ticket outranks nobody.
  - **D15 holders:** `Holder` gains the gate key.
  - **D15 crashed waiters:** the chooser counts only held tickets and removes unheld stale ones of any rank.
  - **Criterion:** the D15 tier0 row gains the Other-behind-Other case and the crashed-waiter case.
- **F41, fixed differently.**
  - **D12 rendering:** the caller renders against its own worktree and rewrites only the copy it sends.
  - **D12 caller-side readers:** the caller's own commands and dirs serve `Command`, `RunDir` and `emptyTierFailure`.
  - **D12 guard settings:** the caller sends them: `gate.busy_quit_sec`, `gate.memory_quit_mb`, the sample period, and the watchdog and memory-guard switches.
  - **PATTERN-gate-farm:** its text now lists the guard settings among what travels, and says a run's Windows sockets are masked. After a gate finding that the rule text ran 358 characters against a 280 cap, the text was shortened to 271 characters.
  - **Criterion:** the D12 parity criterion gains the missing-tier-tag case.
  - **Not made:** `noTestNotice` stays out of the caller-side readers, for the reason in the frontmatter.
- **F42, fixed as proposed.** In D11, every spawn line of `internal/gaterun` in runner mode names the tier alone, the prebuild's `go build` line included.

## Self-check

- fix-consistency, MEDIUM, D12 still rendered with the farm's `tree` as root and left `Command` unstated: fixed (render against own worktree, rewrite the sent copy, `Command` named).
- fix-consistency, LOW, the shortcut target hard-coded the default install directory: fixed (target names `<install directory>/start-<hub>`). Merged with fix-claims 3.
- fix-consistency, LOW, the Constraints' "the tmpfs mount" read as covering the masks: fixed ("the RAM root's tmpfs mount").
- fix-way-forward, LOW, a second hub's paste overwrote the one start script: fixed (one script and shortcut per hub).
- fix-way-forward, LOW, the 260-character tier0 check could not fail: fixed (the criterion pins that the target holds no pairing field).
- fix-proposal, MEDIUM, the masks had no size: fixed (256 MB each, a named constant).
- fix-proposal, MEDIUM, a crashed rank-0 waiter's ticket was never cleaned and kept counting: fixed (only held tickets count; unheld stale tickets of any rank are removed).
- fix-proposal, MEDIUM, the `/mnt/wslg` refusal could stop every start: fixed (refusal dropped, the masks cover WSLg, the D21 trial checks the mount).
- fix-proposal, LOW, a refused size remount had no stated outcome: fixed (keeps the old size, logged, trims bring it down).
- fix-claims, MEDIUM, "no disk-backed writable path" was false (`/var/crash`, the run user's home): fixed (read-only bind remount of `/` in the runner's namespace, plus a criterion).
- fix-claims, LOW, `noTestNotice` is no caller-side reader: fixed (removed from D12).
- fix-claims, LOW, the target fixed the default install directory: merged with fix-consistency 2.

## Disputed

None.

## Deferred

None.

## Rulings

None on a `decision`-class finding.
The parent's answer #3875 on F35, a `design` finding, is recorded under F35 above.
