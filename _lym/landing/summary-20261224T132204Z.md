# One switch per hub for farm runs

`gate.farm.enabled` alone now decides whether a hub's code may leave its machine for a farm.
The keys `gate.farm.peers`, `gate.farm.ssh`, `gate.farm.transport` and `gate.farm.listen` leave the template, and nothing reads them.
Three of them already decided nothing, and the peer list repeated what the machines' own roles say.

- **Retired keys.** A config file keeps the four keys, so a machine on an older `lym` still reads them.
  A load warns of each one it finds and names the command that removes it from that layer.
- **Placement.** A tier run weighs every linked machine that takes this machine's runs, and equal candidates go by machine name.
  The hub's listener and the peer service name each hub with the farm on to every linked peer.
  A machine that did not join with `--send` still sends no code.
- **Notice.** Each hub with `gate.farm.enabled` true gets one mail that its code may now go to every such farm.
  It changes no setting.
- **Throttle.** `lym gate farm throttle` lists and takes a farm machine by its machine name, no longer by its SSH host and port.
  The machine's state directory has that name too.
  The next gate call moves a directory with the earlier name, so a throttle in force goes on.
  The hub view shows the machine name with the recorded SSH address.
- **Docs.** `docs/gate-farm.md` is one guide for a farm on the tailnet, one over SSH and one in WSL.
  `docs/overview.md`, `docs/hub-view.md` and the config and farm patterns follow; the language guides named no removed key or verb.
- **Names.** Help texts, comments and the orch template use neutral example machine names.

## Design decisions

- The four keys stay in the files instead of being dropped, since hubs share tracked config with machines that may run an earlier build.
- A hub that listed only some of its peers now reaches all that take its machine's runs.
  To keep a machine out, change that machine's `--farm-for`, or block it with `lym peer block`.
- Until the first gate call after the upgrade, `lym gate farm throttle status` lists a farm machine under its earlier name.

## Tests

No test has been run on this change; the changed packages compile and vet.
Existing tables cover the retired keys in both config files, the one notice per hub, placement by machine name and the moved throttle.
`TestFlagFarmKeys` replaces `TestFlagFarmTierParallelPerTier` and covers both farm notices.
Rows for peer lists, for the retired keys' values and for picking a throttle by SSH host are gone with what they tested.

## Merge danger

**Door:** one-way
**Blast radius:** hubs
