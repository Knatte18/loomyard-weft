# Farm user's server follows the release its machine holds

In farm-user mode the farm server followed no release on its own machine.
A deploy there reached a machine that only sends runs to that farm
only after a caller pushed a newer release or the peer setup script ran again.

The operator's peer service now shares the release the machine holds with the farm user's server,
and the server takes it, then offers it to its callers.

## What changes

- The peer setup script makes `/var/lib/lymfarm-release`, owned by the operator and readable by the farm user.
- At each sync the peer service copies the held release there: manifest, signature, plugin tar and `lym`.
  It shares only a release that verifies against the trusted key and whose `lym` is the installed one,
  so a dev build or a hand deploy shares nothing.
- The farm user's server reads the share at its start, at each change there and on a timer that backs off to a minute.
- A production deploy on a serving machine that holds the release key now reaches the farm user's server within a minute.
  A deploy without the key signs no release, so its `lym` is shared only when it matches a release the machine already holds.
- `PeerSetupRevision` rises to 2, so `lym peer start` names the setup script as lacking until it runs again.

## Design decisions

- The share is not trusted.
  The server judges a shared release as it judges a caller's push:
  its own pin, a newer serial, no earlier refusal, the plugin's tree hash, the `lym` digest and a probe before the swap.
- A release whose `lym` the server already runs is stored and offered without a restart.
- The writer removes the signature first and writes it last,
  and checks the copied `lym` against the manifest, since a deploy renames a new `lym` into place without the install lock.
- A release whose parts fail their check is not staged again until the share is written anew.
  A system call failure on the farm machine is retried at the next read.
- A server in test mode follows no share.

## To check by hand

- On a farm-user machine, run the peer setup script again, deploy with the release key,
  and confirm the farm user's server restarts as the new `lym`.
  The added tests use temporary directories and do not cover the two real users or the directory's ownership.

## Merge danger

**Door:** two-way
**Blast radius:** farm
