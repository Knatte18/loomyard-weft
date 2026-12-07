# Pair the farm once per host machine, not per hub

`lym gate farm pair` wrote a setup script into each hub's `.lym/farm/`, and the operator ran it on the farm machine once per hub.
What the farm machine trusts is the same for every hub on one machine: that machine's SSH key.
This change makes the farm machine's setup a once-per-machine step, and a new hub on a paired machine sets itself up over SSH.

## What changes

- **One setup script per farm machine.**
  `pair` now writes the script to `farm-machines/<host>-<port>/lymfarm-setup.cmd` under the per-user lym state directory,
  beside a `machine.json` record that maps each paired hub's path to the OS packages its runs need.
  The script installs the packages of every hub in the record, so whichever hub wrote it last, it serves them all.
  The record and the script are written under one lock (`state.UpdateJSON`), so two hubs pairing at once leave a script that matches the record.
  A recorded name that is no Debian package name is refused, since the record lives outside every hub and its names reach a script run as root.
- **pair asks the farm machine before asking the operator.**
  After writing the script, `pair` logs in over SSH as the farm user and runs `dpkg-query` for the hub's packages (`probeFarmPackages`).
  - A farm machine that does not answer, or refuses the key, gets the old message: run the script there.
    pair skips the start in that case, which before ran into the same failure a second time.
  - One that trusts the key and holds every package needs no step there; pair says so and starts the farm.
  - One that trusts the key but lacks a package names the lacking packages and asks for the script once more, then starts the farm.
  The envelope gains `farm_trusts_key` and `farm_lacks`.
- The hub's token, listener address and start script already travelled over SSH in the start, and still do.
- `sshRefusal`'s refused-key error now wraps a sentinel, `errFarmKeyRefused`, with its text unchanged.
  The ssh invocation the start and the probe share is `farmSSHCommand`.
- `docs/gate-farm.md`, `docs/overview.md`, the package doc's Farm section and `pair`'s help describe the per-machine pairing and the per-hub step.

## Design decisions

- **Packages are not installed over SSH.**
  The request was for a new hub to set up its packages over SSH as well.
  Installing an OS package needs root, and the farm keeps root steps out of the hub's reach:
  the hub logs in as the unprivileged farm user alone, and every root step runs from the setup script on the farm machine (`PATTERN-gate-farm`).
  A sudo rule for the farm user would hand any process that can read the hub machine's key a way to run package maintainer scripts as root.
  So a lacking package is the one case that still runs the script, and pair names exactly which packages are lacking.
- **A script per SSH host and port, not per farm machine identity.**
  The directory is keyed by the resolved host and port, the only identity this side holds before a login.
  A hub that reaches the same farm machine at another address gets a script of its own, which is harmless: each authorizes the same key.
- The hub's old `.lym/farm/lymfarm-setup.cmd` from earlier pairings is left in place; it still works, since packages only add.

## Tests

- `TestWriteFarmMachineSetup`: two hubs' packages merge into one script, a hub's re-pairing replaces only its own packages,
  an IPv6 host makes a plain directory name, and a record naming no Debian package is refused.
- `TestLackingPackages`: the parse of the probe's output.
- `TestFarmPair` reads the script from its new place.
  It then pairs against a stand-in `ssh` that answers the probe, once with `tmux` lacking and once with every package held,
  and checks the two messages.

## Merge danger

**Door:** two-way
**Blast radius:** farm
