# Peer approve always asks for hubs and slots; add lym version

On a two-machine trial, `lym peer approve neve` printed a plain approval that admitted the peer for no hub with a cap of 1.
The next farm call was then refused.
That approve, like an `--offer` approval, showed no pairing code and asked for no yes.
Only an approve with `--hubs` and `--slots 8` let work through.
There was also no way to ask which lym a machine runs.

## What changes

- **Every `lym peer approve` shows the pairing code and asks for the operator's yes at a terminal.**
  This covers a pending offer, an `--offer` token and a change of an already approved peer.
  For a change, the code comes from this machine's offer and the peer's key in the record, so both machines still show one code.
  With no terminal the verb refuses, and the refusal names `--hubs` and `--slots` when the command line lacks them.
- **Without `--hubs`, it lists the candidate hubs by number and asks which to admit.**
  From an offer, the candidates are the offer's hubs plus those accepted already.
  For a change, they are the peer's accepted and declined hubs.
  An empty answer takes every listed hub except those the record lists as declined with the same packages.
  An approval that would leave the peer with no hub is refused, naming `--hubs`.
- **Without `--slots`, it shows this machine's slot capacity and where it comes from.**
  The operator keeps it with Enter or types another count.
  The capacity is the first of these that exists:
  - the retired `gate.farm.slots` a hub's machine file still sets, which is the count the farm ran on before peer approvals sized its pool;
  - the largest `gate.slots` of the machine's live hubs;
  - two slots per 16 hardware threads.

  `default_slots` in the result now reports this capacity.
- `gateslot.LoadConfig` keeps the retired machine-file `gate.farm.slots` as `Config.RetiredFarmSlots`, beside the existing warning.
- **New `lym version` (`internal/versioncli`).**
  It prints the running build: the shortened commit (marked when the tree was modified), the full revision, the commit time and the stamped channel.
  It also prints the serial of the release in this machine's release directory, or a note that it holds none.
  A manifest that does not read is named in `release_error` and does not fail the verb.

`docs/gate-farm.md`, the `peercli` and `gateslot` package docs, `pattern/PATTERN-peer-join.md` and `docs/overview.md` follow the new behaviour.
A sandbox scenario (S14) covers `lym version`.

## Design decisions

- The slot default is never taken silently, because every possible source can still come out at 1 or 2 slots.
  The operator confirms the figure on screen, and a non-interactive approve must name `--slots`.
- `lym version` is its own CLI module with its own table test, not a `peercli` verb, because each module exposes one `Command()` subtree.
- A hub declined earlier is listed but not in the default.
  That way an operator's earlier "no" is not undone by pressing Enter.

## To check by hand

- Run `lym peer approve <machine>` at a real terminal with no flags.
  The hub list, the slot question and the yes all read stdin through one buffer.
  Check that answers typed ahead reach the right question.

## Merge danger

**Door:** two-way
**Blast radius:** peer
