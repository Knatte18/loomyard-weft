# Farm user's server follows the release its machine shares

A farm user's server, the one at `/var/lib/lymfarm/lym`, used to change its `lym` only when a caller pushed or deployed a newer release, or when the peer setup script ran again.
So a deploy on a farm-user serving machine never reached that machine's farm server.
It also never reached a machine that only sends runs to it, since the farm offers callers only the release it runs.
Now the farm user's server follows the release its own machine holds.

## What changes

- **A release share on farm-user machines.**
  The peer setup script makes `/var/lib/lymfarm-release`, owned by the operator's user, mode 0755, like the policy directory.
  Its revision rises to 2, so `lym peer start` names it as lacking until the operator runs it again.
- **The peer service shares the machine's release.**
  On a machine with the farm user, every peer-service sync (at start, on a peer-record change, and once a minute) calls the new `lymrelease.Share`.
  `Share` copies the release in the operator's release directory, with its `lym`, into the share as world-readable files.
  It copies only a release that verifies against the key the machine trusts and whose `lym` is the installed one, so a dev build or a hand deploy shares nothing.
  It reads under the machine's install lock, writes nothing when the share already holds that release, and writes the signature last.
- **The farm user's server follows the share** (`lymnet/farmserve/sharedrelease.go`).
  It reads the share at start, when the directory changes, and on a timer that backs off to a minute.
  This is the same watch loop the own-user server uses for its machine's release, now factored into `followRelease`.
  A release there passes the checks a caller's push gets: it verifies against the farm's pin, its serial is above the stored, running and pending ones, and neither its build nor its serial was refused.
  Its plugin tar is copied into the install directory and must match the manifest's tree hash.
  - A release of the `lym` the server already runs is stored, so the farm offers it to callers.
    This is the usual state right after the peer setup script installs the operator's `lym`.
  - Any other release's `lym` is copied in, checked against the manifest's SHA-256, and taken as an update.
    The update then goes through the existing path: it waits for active runs, is probed and swapped, and the server restarts.
    A failed probe refuses the build for good, as for a push.
- **Updates no caller sent.**
  `giveUp`, `await` and `dropUnpinned` no longer reach for a caller connection when an update has none.
  A refusal of such an update is logged instead.
  A caller that asks while a shared update is pending is told that the farm is taking its machine's release.

## Design decisions

- The share holds public, signed data only, and the farm trusts nothing about whoever wrote it.
  It verifies the signature against its own pin, so the operator's peer service is a carrier, like any caller.
- The peer service is the share's one writer: it is the long-running operator process on a farm-user machine and already keeps the policy file there.
  A local deploy therefore reaches the share within a minute, and a release the peer service installs reaches it at the service's restart.
- No test server follows a share: a `-test-root` start clears `Options.ReleaseShare`.

Docs: `docs/gate-farm.md` gains a section on how a farm user's server follows its machine's release.
`pattern/PATTERN-lym-release.md` names the new clause and the tests that hold it.
The package docs of `farmserve`, `lymrelease` and `peerengine` are updated too.

## To check by hand

The new tests run against temp directories and a script `lym`.
Nobody has yet run the whole path on a real farm-user machine:
1. Run the peer setup script again.
2. Deploy on that machine.
3. Watch the farm server swap within about a minute.
4. Watch a sending machine take the release from the farm's offer.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A farm that swapped to a shared release keeps it after a revert, and the share directory stays on machines whose setup script ran.
