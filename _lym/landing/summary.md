# Pair the farm once per host machine, not per hub

`lym gate farm pair` wrote a setup script into each hub's `.lym/farm/`, and the operator ran it on the farm machine once per hub.
What the farm machine must trust is the SSH access of the hubs' machine, which its hubs normally share.
The setup script is now one per farm machine,
and a new hub on a paired machine sets itself up over SSH unless the farm machine lacks one of its packages or its key.

## What changes

- **One setup script per farm machine.**
  `pair` now writes the script to `farm-machines/<host>-<port>/lymfarm-setup.cmd` under the per-user lym state directory,
  beside a `machine.json` record of each paired hub's path, the OS packages its runs need and the public key its `ssh` offers.
  The script installs every recorded hub's packages and authorizes every recorded key, so it serves them all.
  A pairing drops each recorded hub whose path no longer exists.
  The record and the script are written under one lock (`state.UpdateJSON`), so concurrent pairings leave a matching script.
  A recorded package name or key of the wrong form is refused, since the record reaches a script run as root.
- **`pair` asks the farm machine before asking the operator.**
  After writing the script, it logs in over SSH as the farm user and runs `dpkg-query` (`probeFarmPackages`).
  - If the farm machine does not answer or refuses the key, `pair` asks for the script to be run there and starts nothing.
  - If it trusts the key and holds every package, `pair` says no setup step is needed and starts the farm.
  - If it trusts the key but lacks a package, `pair` names the lacking packages, asks for the script once more
    and starts the farm.
- A package that an installed one provides counts as held, both by `pair` and by the setup script,
  which installs only what is lacking.
- The JSON envelope gains `farm_trusts_key`, null when the farm machine did not answer, and `farm_lacks`.
- `sshRefusal`'s refused-key error now wraps `errFarmKeyRefused`, with its text unchanged.
  The start and the probe share `farmSSHCommand`.
- `docs/gate-farm.md`, `docs/overview.md`, the package doc and `pair`'s help describe the new pairing.

## Design decisions

- **A new hub's packages are not installed over SSH**, unlike its token, listener address and start script.
  Installing an OS package needs root.
  The hub logs in as the unprivileged farm user alone, and every root step runs from the setup script (`PATTERN-gate-farm`).
  A sudo rule for the farm user would let any holder of the hub machine's key run package maintainer scripts as root.
- **The script is keyed by SSH host and port**, as `ssh` resolves them from the destination.
  A hub that reaches the same farm machine at another address gets a script of its own.
- An old `.lym/farm/lymfarm-setup.cmd` in a hub is left in place.

## To check by hand

- The changed batch script has not been run on a Windows farm machine.
  Steps 3 (install only what is lacking) and 5 (authorize several keys) are the ones that changed.
- The `${Provides}` output that the probe and step 3 parse was checked on Ubuntu, not on the farm's distribution.
- Whether leaving a lacking package to the setup script, instead of installing it over SSH, is justified
  (`internal/gatecli/pair.go`, the lacking-package branch; see "Design decisions").
- Step 1 of "Moving a root-paired farm to the farm user" in `docs/gate-farm.md` is reworded for the new behaviour:
  on a refused key `pair` now names the script and starts nothing.

## Tests

- `TestWriteFarmMachineSetup`: merging two hubs' packages and keys, re-pairing, dropping a removed hub,
  the directory name for an IPv6 host, and refusing a bad or unreadable record.
- `TestLackingPackages`: the parse of the probe's output, provided names included.
- `TestFarmPair` reads the script from its new place,
  and pairs against a stand-in `ssh` with `tmux` lacking and with every package held.
- No test asserts `farm_trusts_key`, `farm_lacks` or the refused-key branch's message.

## Merge danger

**Door:** two-way
**Blast radius:** farm
