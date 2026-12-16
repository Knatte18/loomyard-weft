# farm: show peer runs, pass releases over peer links, document peers

A machine that runs gate tiers for peers now shows what it runs, a deployed release travels both ways over peer links,
and `docs/gate-farm.md` covers peers.

## What changes

- The farm server writes a status record, `peer-runs.json`, of the runs holding its slots:
  sending machine, hub, tier, slot numbers, start and the sender's expected duration.
- `lym farm watch` shows the record as one row per run with progress against the expected duration,
  redrawing at most once a second.
- In the hub view, every hub's `gate-runs` panel shows these runs as one group for peers,
  and its `farm` panel lists this machine's peers, including on a machine with no farm machine.
- On a distribution that holds no hub, the farm setup script keeps a `lymfarm watch` window open beside `lymfarm SSH`.
  Its retry backs off from 5 to 60 seconds.
- The peer setup script makes the status directory `/var/lib/lymfarm-status`.
- An own-user server notices a release its machine installed by another way, such as a local deploy,
  restarts on it once its runs end and offers it to the senders it serves.
- A listener no longer drops a release offer that arrives while it is taking another.
  The offer waits, at most one per farm.
- `docs/gate-farm.md` describes peer approval, offers and keys, serving limits, the forced-command login,
  the status views and releases over the links.
  `glossary-core.md` gains a **peer** line.
- Tests pin that the status record renders as `lym farm watch` rows
  (`TestTheStatusRecordFollowsTheRunsAndRendersAsWatchRows`)
  and as `gate-runs` rows labelled with the sending machine and hub
  (`TestGateRunsPanel_GroupsTheRunsForPeersByMachineAndHub`).
- `TestAReleaseOfTheServersMachineInstallsOnTheMachineItServes` pins that a release offered over a peer link,
  in the direction away from the deploying machine, installs on the receiver.

## Design decisions

- The status record lies outside the install directory and the RAM root, and every runner masks it,
  since it names every peer's hubs and runs.
- On a farm-user machine the farm user writes it (directory 0755, record 0644) and the operator's user reads it.
  In own-user mode it is `farm-own-user-status` under the per-user state directory, mode 0700.
- The record names the server's process, so readers drop the runs a killed server left behind.
- A farm user's server does not follow a release the operator installs on that machine.
  It takes a new `lym` only from a caller's push or the next run of the peer setup script.
  Following the operator's release is left to later work.
- The setup script decides that a machine only serves by finding no hub record in any `/home/*/.local/state/lym`,
  so a user who moved the state directory goes unseen.

## To check

- A farm whose peer setup script ran before this change shows no peer runs until the script runs again.
- The `lymfarm watch` window and the two setup scripts were changed as generated text.
  Run them on a real farm machine to check that the window opens, waits for `lym` and then shows runs.
- `internal/gatecli/farmssh.go`: check that the setup script's hub check takes the state path and the `hub_path` key
  from the constants in `internal/standalonestate` and `internal/hubregistry`, not from repeated literals.
- `internal/gatecli/farmssh.go`: check that the watch window's retry backs off,
  and that `pattern/PATTERN-daemon-wakeups.md` lists the wait.
- `internal/farmserve/serve.go`: only an own-user server follows its machine's releases.
  A deploy on a farm-user machine therefore does not reach a peer that only sends runs there
  directly from that machine's farm server; check that this is acceptable.
- Check the door below: an own-user server pushes releases outward, and `peer-runs.json` is read by another binary.

## Merge danger

**Door:** one-way
**Blast radius:** farm
