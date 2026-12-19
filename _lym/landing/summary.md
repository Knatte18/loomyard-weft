# Run the release gate here while every farm lacks only its release

With `beam.gate_host: farm`, every production deploy that changed the lym build failed at its release gate.
The farm machine runs the previous release and refuses the hub's runs until a newer signed release reaches it.
The deploy signs that release only after `lym gate test --gate release` passes,
so no peer could ever take the call that would let it update.

## What changes

- `lymnet/farmlisten` marks a connected farm with `awaits_own_release` in the listener's state record
  when the farm's build-down cause comes down to one thing: it lacks a release of the hub's own lym.
  That holds when this machine is a production build that signs releases (its trusted key is its own)
  and holds no verified release whose lym is the installed one.
  This covers both kinds of farm: one that takes releases, and one that is sent a release's lym.
  A dev build, a machine that only pins another machine's key,
  and a machine whose installed lym is already its signed release all leave the mark unset.
- `lymnet/farmcore.DecideRoute` takes two new facts: `RouteFacts.ReleaseGate` and `PeerStanding.AwaitsRelease`.
  When a farm-host call is the release gate and every listed peer refuses only for that lack,
  this machine counts as a candidate, so the run goes `RouteHere`.
- `internal/gatecli` passes the mark through the listener leaser's refusal into the route facts,
  and sets `ReleaseGate` from the call's gate key.
  A run placed here this way prints that it is the release gate key and that every peer lacks only the release its pass lets this machine sign.

Every other farm-host call is unchanged.
It still waits for a peer, or fails with each peer's cause.
The same goes for a release gate call where any peer is down, or refuses, for some other reason.
After the gate passes, the deploy signs the release and replaces each hub's listener, as it already did,
and the new listener pushes the release to the farm.

## Design decisions

- The rule needs a structured mark in the listener record.
  Parsing the build-down cause text would have been fragile.
  The listener is the side that knows the held release, the trust and the installed build,
  so it decides, and the gate call only reads the flag.
- A farm whose `Down` is also set (for example, an update under way) does not count as lacking only the release.
- A row this machine keeps off itself (`lym peer keep-off`) still bars this machine, even for the release gate.

## Tests

- `TestDecideRoute` (`lymnet/farmcore`) gains rows for three cases:
  the release gate running here when every peer lacks only the release,
  failing when another peer is down for another cause,
  and another gate key failing despite the same peers.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` (`lymnet/farmlisten`) gains rows for the mark,
  with a signing machine on both farm kinds.
  It also checks the mark stays unset for a dev build, for a pin-only machine
  and for a signing machine already on its release.
  The former dev-build subtest is now a row of that table.
- A `internal/gatecli` farm test reads a listener record carrying the mark.
  It checks that a farm-host release gate call decides `RouteHere` and a farm-host call of another key decides `RouteFail`.

## To check by hand

Run a production deploy that changes the build, on a hub with `beam.gate_host: farm` and an older-release farm peer.
The release gate's tier runs should run on the deploying machine, the release should be signed,
and the farm should then take the new release.
This was not run.

## Merge danger

**Door:** two-way
**Blast radius:** farm
