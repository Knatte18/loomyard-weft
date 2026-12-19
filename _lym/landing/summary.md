# Make every peer approval confirm hubs, slots and code; add lym version

`lym peer approve` could report `ok` while admitting a peer for no hub, at a default of 1 slot.
The peer's first run was then refused,
and because the approved caps size the farm's slot pool, a silent low default could cut a farm's capacity.
A change to an approved peer, or an `--offer` approval, also showed no pairing code and asked nothing.
This change also adds `lym version`, so a check of two paired machines can tell which build each one runs.

## Approval behaviour

- Every form of approval (pending offer, `--offer` token, change of an approved peer)
  shows the pairing code, the hubs with their OS packages and the slot cap, and asks for a yes at a terminal.
  Without a terminal it now refuses, even with `--offer`, `--hubs` and `--slots` all given,
  so a script can no longer approve from a token.
  The refusal names whichever of `--hubs` and `--slots` the command line lacks.
- Without `--hubs`, the verb lists the candidate hubs by number and asks which to admit.
  For an offer these are the offered hubs and those already accepted,
  and an empty answer leaves out a hub declined before with the same packages.
  A new public key at a farm-user machine still revokes the hubs accepted before, so they are not carried over.
  For a change of an approved peer they are the accepted hubs, taken by default, and the declined ones.
- An approval that would leave the peer with no hub is refused.
- Without `--slots`, the verb shows this machine's slot capacity and its source; Enter keeps it, a typed count replaces it.
  The sources, in order:
  the retired `gate.farm.slots` a live hub's machine file still sets,
  else the largest `gate.slots` of the live hubs,
  else two per 16 hardware threads (at least one) when there is no live hub.
  The `--slots` flag's default of 1 is gone.
- A token from a machine other than the named peer is refused before any question.

`default_slots` in the result was the count derived from the hardware threads and is now that slot capacity.
It is left out when `--slots` is given and the capacity cannot be read.

## Related changes

- `gateslot.LoadConfig` keeps the retired `gate.farm.slots` as `Config.RetiredFarmSlots`,
  and its warning says an approval with no `--slots` offers the count.
- `peerengine.Approve` gives a declined hub re-admitted by a change the packages it was declined with.
- `lym version`, in the new `internal/versioncli`, prints the running build and the release serial this machine holds,
  or a note that it holds none.
  A release that cannot be read is reported in `release_error` without failing the verb.

## To check by hand

- Re-admitting a declined hub on a change of an approved peer (`Approve` in `lymnet/peerengine/record.go`,
  `hubChoices` and `hubPackages` in `internal/peercli/approve.go`):
  confirm the record and the confirmation text both carry the hub's OS packages.
- One case is not covered: when approving from an offer, `--hubs` can name a previously declined hub
  that the offer does not list.
  It is recorded with no packages and its declined entry is dropped; the confirmation text shows `none`.

## Merge danger

**Door:** two-way
**Blast radius:** peering
