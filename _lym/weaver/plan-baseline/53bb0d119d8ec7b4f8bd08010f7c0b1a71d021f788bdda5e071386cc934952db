---
format: 5
approved: true
language: go
---

# Plan: lym peer start, sshd's keys command, root steps run once and the restart after a reboot

sshd asks the farm user's `lym` for the peers' keys, through a root-owned wrapper and a `Match User` drop-in, and the policy, carrying each peer's public key, is the farm account's login allow-list (D8).
The farm machine's own `lym` writes both root steps, which carry no peer or hub data and run again only for a new revision, a package or a port; the hub side stops writing the Windows script (D9).
A logon task, systemd user units and lingering bring the farm back after a reboot (D10), and `lym peer start` is the one start step, which `lym machine start` follows (D11).
Revoked and dropped ports stay parked until a boot, a key change parks the old key's ports, and a forward rechecks the policy each minute.

## Card Index

1 — parked-ports-by-boot — setup records under a new root-owned directory, parked ports freed by a boot, a key change parks the old ports, no verb raises a revision
2 — policy-public-keys — the policy carries each peer's key; KeyLines, SyncPolicy and HasFarmUser
3 — keys-farm-mode — `lym farm keys <user>` prints the key lines for the farm user alone
4 — root-step-scripts — the peer setup script with the keys drop-in and the Windows script with the logon task, written by WriteRootSteps; verbs write no script
5 — held-forward-under-sshd — a revoked or replaced key's held `ssh -N -R` keeps its ports parked under a real sshd
6 — forward-policy-recheck — the entry's forward rechecks the policy each minute and ends when the peer's ports changed
7 — peer-service-mode — `lym farm peer-service`, a long-lived mode that syncs the policy from the record
8 — farm-process-units — systemd user units, lingering and the detached starts in farmserve, over a recorded systemd boundary
9 — start-engine — peerengine.Start records the mode and port, writes the root steps and names the lacking ones
10 — peer-start-verb — `lym peer start` with units and starts, and the verbs' notes name it
11 — offer-destination — an offer names the login user, tailnet address and recorded port with no --ssh
12 — machine-start-units — `lym machine start` starts through units and starts the peer service
13 — hub-drops-windows-script — gatecli stops rendering and writing lymfarm-setup.cmd
14 — way-forwards-name-peer-start — refusals that named the peer setup script after an approval name `lym peer start`
15 — farm-docs — docs and the gate-farm background follow

## Shared Decisions

### Decision: root-step records

- **Decision:** both root steps record what they ran in root-owned JSON files under `netdirs.FarmSetupRecordDir` (`/var/lib/lymfarm-setup`): the peer setup script its revision, boot and port, the Windows script its revision and port.
  `PeerSetupRevision` and `WindowsSetupRevision` are code constants that rise only when a script itself changes; `KeysDropInRevision` is the revision that brought the keys drop-in.
  The old `setup-applied` file, `Record.Setup` and `RevokedPeer.Setup` are no longer read.
- **Rationale:** D9's new file name; a root-owned directory keeps the records a root step's alone, and the directory exists before the policy directory does.
- **Applies to:** cards 1, 4, 9

### Decision: boot id seam

- **Decision:** `peerengine.Dirs` carries `BootIDFile` and `SetupRecordDir`; a test hands its own files, and an empty field reads as an unknown boot or no record, which frees no parked port.
  lymnet imports no lym package, so `internal/proc.BootID` is not reused.
- **Applies to:** cards 1, 5, 9

### Decision: packages

- **Decision:** the Windows script installs no package; the peer setup script installs `openssh-server`, `git` and `tmux` and any package `RootSteps.Packages` names, and `LackingRootSteps` names the peer setup script when dpkg lacks one.
  Which packages an approval carries is D13's, outside this part, so `RootSteps.Packages` is empty here; the listener's `packages` word stays, and its line names the farm machine's root step for the lacking packages, `sudo apt-get install --no-install-recommends <packages>` in its distribution, until D13 carries them into the peer setup script.
- **Applies to:** cards 4, 9, 13

### Decision: where the units live

- **Decision:** the units, lingering and the detached starts of the peer service and the own-user server live in `lymnet/farmserve`, which owns the modes they run and the exit statuses the farm server's unit names; `peercli` and `machinecli` call them.
  The choice between a start through a unit and a direct start is `farmserve.UnitStarts` alone, whose seams only `farmserve`'s own tests set.
  `systemctl` and `loginctl` are one outside boundary, reached through `UserUnits.Run`; its stand-in is `farmkit.Systemd`, which replays recordings in `farmkit`'s testdata, held by a tier3 contract test.
- **Applies to:** cards 8, 10, 12

### Decision: discovery port

- **Decision:** `netdirs.PeerDiscoveryPort` is 42099, below the pinned range, so the Windows logon task can proxy it on the tailnet address; peer-service-pairing's discovery listens on it.
- **Applies to:** card 4

### Decision: test tiers

- **Decision:** each acceptance criterion's test sits at the lowest tier its modules run in, per PATTERN-test-speed: the record's parking, the policy sync, the start rules and `lym peer start` over the recorded systemd boundary are tier0; what needs a real sshd, a farm process or a shell is tier1; the systemd contract is tier3.
  Every tier1 part of a criterion (the login through the keys command, the held forward, the forward's end) has its tier1 test.
- **Rationale:** a criterion's tier names where its slowest part runs; a pure rule tested in tier1 would only be slower.
- **Applies to:** all cards

### Decision: tier0 budget

- **Decision:** the new and widened tier0 tests add about 3.2 s to one tier0 run: card 1 0.5 s, card 2 0.3 s, card 4 0.2 s, card 7 0.3 s, card 8 0.3 s, card 9 0.5 s, card 10 0.9 s, card 11 0.1 s, card 12 0.1 s, card 13 none; within the 60 s budget.
- **Applies to:** cards 1, 2, 4, 7, 8, 9, 10, 11, 12
