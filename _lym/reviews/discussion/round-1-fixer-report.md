---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The swap, binfmt and drive-mount probes are made as proposed, but the WSL_INTEROP socket probe is not: nothing shows that [interop] enabled=false removes WSL init's /run/WSL sockets, so the probe could refuse a Septim set up correctly. The interop probe rests on the binfmt entry, the mechanism that starts a Windows program, and the runner's environment never carries WSL_INTEROP (D11). The drive-mount probe matches only sources with a drive letter, so WSL's own driver mounts under /usr/lib/wsl pass."
  - id: F7
    disposition: fixed-differently
    reason: "The final override set is made as proposed, but the runner sets the run marker to its own pid as its namespace sees it, not to a run id: the marker's value is read as a pid and checked for ancestry (internal/gatecli/run.go:173, :176, :861), so a run id would make a nested lym gate test read as top-level."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Holding only the updating caller's grants, as proposed, lets the other caller's steady load keep the server from ever reaching no active run, so the update could wait forever. D7 instead holds every caller's new grants while an update is pending, which bounds the wait by the longest active run's timeout; the Bound states that cost."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed-differently
    reason: "The install takes -o DPkg::Lock::Timeout=300 as proposed, but whether apt-get update applies that option to the lists lock is unverified (Neve's apt 3.2.1), so the server retries apt-get update every 5 s while its output names a held lock, within the same 300 s bound."
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: fixed
  - id: F30
    disposition: fixed
  - id: F31
    disposition: fixed
  - id: F32
    disposition: fixed
  - id: F33
    disposition: fixed
  - id: F34
    disposition: fixed
---

# Round 1 fixer-report — discussion

I validated every finding's premise against the code: `internal/gatecli/run.go:681-695`, `tierrun.go:130-240` and `:580-640`, `internal/gateslot/wait.go`, `priority.go`, `detachfront.go:495-545`, `strayfiles.go`, `child.go`, `tools/deploy/main.go`, `pattern/PATTERN-lym-files.md:72`, `internal/lymtemp` and `internal/buildvcs`.
Every premise held.

## Changes

All changes are in `_lym/discussion/decision-record.md` unless the entry says otherwise.

- F1: D2's bootstrap fetches by SHA-256 and sends no token. The listener serves the `lymfarm` that pair kept under its digest, and the snippet checks the answer with `sha256sum` before it runs anything. The Bound now says what an observer learns, and "holds no hub code" is gone. An Evidence paragraph gives the Neve command output, and says that Septim's copy is inferred. A D2 criterion covers a wrong digest.
- F2: D1 builds `lymfarm` with `CGO_ENABLED=0`, and a new D1 `tier1` criterion reads that from the binary's build info. In D2 the snippet writes a fetch to a temporary name, checks it, probes it and then renames it into place. Each start probes the installed server and fetches again on a failure. D7's Bound now names the frozen-frame path, through the handshake version the pairing carries.
- F3: In D2 the server takes a lock in the install directory. A second start hands its pairing to the running server over a root-only socket, and the sweep in D10 runs only once the lock is held. A D2 `tier1` criterion covers this.
- F4: In D17 the rerun releases the farm lease and takes a local lease with its own Wait record, and its file listing is taken once that lease is held. The D17 criterion is extended.
- F5: In D10 and D11 the runner opens an `internal/lymtemp` root in the run's `tmp` sibling. The `TMPDIR` length is worked out on the full path, at most 32 characters. The D11 criterion is extended.
- F6: fixed differently (see frontmatter). D9 adds the swap, binfmt and Windows-drive mount probes, and D11's Bound names which channels the code closes and which stay with the operator. The D9 criterion covers each probe.
- F7: fixed differently (see frontmatter). D11 adds `internal/gaterun`'s final override set and the replaced marker and slot entries. The D11 criterion is extended.
- F8: D12 states how `internal/gaterun` splits the work between caller and runner, and lists the guard facts the result message carries.
- F9: In D7 the build id is the SHA-256 of `lymfarm`. In D1 the install step writes `lymfarm` first. The D7 criterion covers a caller whose build differs only by a dirty tree.
- F10: fixed differently (see frontmatter). D9 adds the build mismatch to the down causes. D7's rationale and Bound state the 10-minute limit as a cost.
- F11: D7 defines `--probe`, keeps the previous binary, and falls back to it from the new server and from the snippet. The D7 criterion is extended.
- F12: In D15 the local queue comes from the pool's priority tickets, which gain a tier and a gate key. In D14 the Wait record gains a host, which only status reads.
- F13: D15 restates the detached front's cap per host and leaves out no-verdict attempts. The D15 criterion is extended.
- F14: In D10 the server mounts its own tmpfs at `/srv/lf` with `size=16g`. D13's trim also fires when free space is under the floor. D19 adds `memory=24GB`, and Open risks names the sizes as first values.
- F15: D10 splits the run directory into `tree` and its siblings. D12's pool lives in a sibling.
- F16: D12 builds the prebuilt `lym` with the caller's identity. D10's Evidence records the stamping. The D12 criterion is extended.
- F17: In D11 and D12 each runner is the init of its own PID namespace, and killing it ends the run. D10 states the order: end the run, free the slot, delete the directory. The D14 criterion covers a process that escaped.
- F18: In D13 the caller runs `go mod download` before it sends, and a module it cannot send becomes a pre-run failure that falls back under D17. The D13 criterion is extended.
- F19: fixed differently (see frontmatter). D8 states the install sequence, and the D8 `tier0` row pins the argv and environment.
- F20: D2's pair refuses on a hub that has not opted in. The D2 criterion covers the refusal.
- F21: D5 binds each proof to its role and keeps a session key per direction. A frame's MAC covers its direction, sequence, run id, type and body. The D1/D3/D5 criterion covers a reflected challenge.
- F22: D11 states the modes of the install and run directories, a separate Go directory, and that a pairing never goes in argv. A Bound covers what runs of different pairings share.
- F23: Constraints add a non-root test mode, name the steps it leaves untested and their seams, and give the Neve evidence for it. The D11 run-user check moves to a Review row.
- F24: D11 now uses the root server's network, PID and mount namespaces with a uid drop, and no user namespace or ambient capability. The first Auto-mode assumption is gone.
- F25: D13's Bound names D15 and D17, and the farm's queue report carries the hold. D4's Bound now cites D17.
- F26: D14 clamps a slot count to the farm's count. The D14 criterion covers this.
- F27: D10 sends the patterns of `core.excludesFile` as well.
- F28: D11 sets `GOTOOLCHAIN=local`.
- F29: D16 keeps a `shared_build` tier local. The D6/D16 criterion covers this.
- F30: in `_lym/discussion/support-log.md`, the Turn 5 line now says one token per hub and one pairing per hub on the farm.
- F31: D11 has runner mode log the spawn line with the tier name alone.
- F32: the `PATTERN-gate-farm` text names everything that travels, in words short enough for the rule-text cap (see Gate repair).
- F33: D2 drops the `.local` candidate, and D3 resolves names through WSL2's DNS forwarding. The assumption is now an Open risks line.
- F34: in D6, pair binds port 0 and writes the host and port it got.

## Self-check

- fix-consistency, MEDIUM, D7 update starvation under another caller's load: fixed differently. It merges with fix-proposal's MEDIUM. The fix of F10 was wrong, so a pending update now holds every caller's grants, and the D7 Bound and criterion say so.
- fix-consistency, LOW, D13 hold unseen by D15 and its margin: fixed. It merges with fix-way-forward's LOW. D15's farm wait counts a hold as ahead, and D13 cites D15's move margin.
- fix-consistency, LOW, the install directory's "only" against the fetch's temporary file: fixed, D11 lists the temporary file.
- fix-consistency, LOW, the Constraints list of `internal/lymdirs` paths leaves out the hub's farm directory: fixed.
- fix-consistency, LOW, stale support-log lines (waiters, ambient capability, port, ledger namespace): fixed in `support-log.md`.
- fix-way-forward, MEDIUM, a frozen-frame change is a dead end under the lock: fixed. The handoff message is frozen and carries the handshake version, and a server handed a pairing of another version drains so that the new start runs. A D2 criterion covers this.
- fix-way-forward, MEDIUM, the cause of a machine set up wrongly reaches nobody, and each start fetches again: fixed. It merges with fix-proposal's MEDIUM. `--probe` exits with a separate code for a machine failure, and the snippet then stops with the cause in the shortcut's window and does not fetch. D19 and the D2 criterion say so.
- fix-way-forward, MEDIUM, the snippet rows cannot run as non-root: fixed. The pairing carries the install directory, and the non-root mode runs the snippet against a test directory without the `wsl` prefix.
- fix-claims, MEDIUM, the result message carries no timed-out fact: fixed. D12's result message carries it, and the caller's own deadline is the timeout plus twice the grace, past which the attempt is no verdict.
- fix-claims, LOW, the apt lock timeout is unverified for `update`: fixed differently. `update` is retried while it names a held lock, within the bound (see F19).
- fix-claims, LOW, the `sha256sum` evidence mixes two packages: fixed. The Evidence states the Neve output and marks Septim as inferred.
- fix-claims, LOW, the `unshare` evidence does not cover the PID and mount namespaces: fixed. I ran `unshare -Urnpf --mount-proc` on Neve: the shell saw itself as pid 1, loopback was up and the fresh `/proc` listed only the namespace's processes. That output replaces the line.
- fix-proposal, MEDIUM, a run id as the marker breaks nested-gate detection: fixed differently. The marker is the runner's pid in its namespace (see F7).
- fix-proposal, MEDIUM, a machine set up wrongly fetches and deletes binaries: fixed, merged with the fix-way-forward MEDIUM above.
- fix-proposal, MEDIUM, update starvation: fixed, merged with the fix-consistency MEDIUM above.
- fix-proposal, MEDIUM, the tmpfs and VM sizes rest on no evidence: fixed. Open risks names them as first values against the study's deadlock warning, and D21's trial measures peak memory beside a full RAM root.
- fix-proposal, MEDIUM, the interop-socket probe may refuse a correct Septim: fixed differently. The socket probe is dropped and the interop probe rests on the binfmt entry (see F6).
- fix-proposal, LOW, a picked port has no way to be picked again: fixed. In D6 the bind failure's cause names pair, and pair picks a new port when the written one is held.

Every fork returned a report.

## Gate repair

The gate that ran after this report found two problems, and both are repaired:

- `pattern-change-over-cap`: the `PATTERN-gate-farm` rule text ran to 301 characters, over the 280 cap. I shortened it to "dialling out", "its excludes" and "a run stays in RAM", and it now names the same kinds of data that travel.
- `citation-path-missing` on the three new D11 and D12 mentions of `internal/gaterun`: each now carries ` (new)`, as D1's mention already did.

## Disputed

None.

## Deferred

None.

## Rulings

None.
