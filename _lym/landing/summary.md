# Deploy a farm's lym over SSH past its own lym, and swap back on failure

A farm-user farm machine used to run its own `lym` as the forced command of every peer key,
and a new release reached it through that same `lym`.
If that `lym` started but could not serve, or could not take the next release, nothing could reach the farm:
the fix pushed next went through the broken binary, and only a manual run of the peer setup script helped.
Now the calling machine drives the update, and the farm keeps a way in that does not depend on its own `lym`.

## What changes

**Farm side (`lymnet/peerengine`).**
The peer setup script now writes a root-owned login, `/usr/local/lib/lymfarm/login`, and makes it the forced command of every peer key.
When a login asks for `release-install`, the script reads a release payload on stdin: a tar of the manifest, signature, plugin tar and `lym`.
It checks that:
- the release key the machine trusts signed the release (`openssl pkeyutl`, Ed25519);
- the release is built for the machine's platform;
- the `lym` hashes to the value in the manifest.

It then stops the running server under the server lock and keeps the installed `lym` and release as the previous ones.
It puts the new release and `lym` in place last.
No `lym` runs during this.
Every other command is handed to `lym farm entry <peer>`, as before.
The trusted key is written into the login when the setup script is rendered.
A machine that trusts no key gets a login that refuses every install.
`WriteReleasePayload` writes the payload, and `Dirs.DeployDir` gives the per-peer caller directory.

**Caller side (`lymnet/farmlisten`).**
A new `Options.Deploys` lists the peers whose farm machines take releases this way.
For those peers the listener deploys instead of pushing over the link:
1. It installs its release through the login.
2. It starts the farm server.
3. It waits up to `DeployCheckBound` (2 minutes) for a Hello that names the release as running.

If the check fails:
- the serial goes into `failed.json`, and no release with a serial up to it is pushed to that peer again, over SSH or over the link;
- the caller installs and starts the kept release, the one that last served there;
- `Deploy.Report` gets one status line with the failure and the outcome of the swap back, and `RecordEvent` records the failure;
- the farm's build-down cause names the failed release.

The caller keeps a release once that peer's farm reports running the release this machine holds.
All hubs on the machine share one deploy directory per peer, `peers/deploys/<peer>/`, and its lock.
A check that a listener's end cuts short leaves `pending.json`, and the next listener picks it up.

**Wiring (`internal/gatecli`).**
`farmDeploys` builds a deploy for each live peer whose destination logs in as the farm user.
The install logs in with the peer key and asks for `release-install`.
The start is `handFarmPairing`, the same path as `lym gate farm start`.
The report goes through `orchcli.NotifyPrime` to the orch of the hub's prime.

`docs/gate-farm.md` and `PATTERN-lym-release` describe the login, the deploy, the check and the swap back.

## Design decisions

- One root-owned login is the forced command and dispatches by the asked command.
  An authorized key gets only one forced command, so the install path and the farm entry have to share it.
  Because root owns the login, neither the farm user nor its `lym` can change the install path or the key it trusts.
- The login accepts a release of any serial, so the caller can install an older release when it swaps back.
  It probes no `lym`: the caller's check of the started server takes the place of the probe.
  PATTERN-lym-release lists this as outside the rule.
  The login grants a peer key nothing new: it installs only a release the trusted key signed, and runs nothing else.
- The swap back uses a release the caller keeps, as the requirement asks.
  A caller with nothing kept yet, such as on its first release to a farm, still pushes over the link.
  That push keeps the farm-side probe and restore.
  Once the farm reports running the caller's release, it is kept.
- A login that installs nothing marks the peer as reached over the link for the rest of that listener's life.
  This covers a farm machine whose peer setup script has not run since this change.
  The listener closes the farm's connection so its next Hello takes the push.
  Existing farm machines get the new path only after the operator runs their peer setup script once.
- An install stops the running farm server, as the peer setup script's own install does.
  A run in flight on that farm then ends with no verdict and falls back to the caller's machine.
- The status line goes to the orch of the hub's prime, which is what "its hub's orch" names.
- The farm machine needs `openssl` for the signature check.
  The login refuses an install without it, and the caller then pushes over the link.

## Tests

- `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` gets a final stage.
  The listener keeps the release the farm serves, then deploys through the real login a signed release whose server starts but never connects.
  The stage checks that:
  - the check fails;
  - the farm is back on the kept release and serves it;
  - the status line names the failed release and the swap back;
  - the farm's down cause names the failed release, with no further push.
- `TestAProbedReleaseIsInstalled` gets a case where the login refuses an unsigned release and a release signed by another key.
  In both, the installed `lym` stays as it was.
- The expected forced-command lines in the peer setup script test now point at the login, and the test checks that the login is written.

## Merge danger

**Door:** two-way
**Blast radius:** farm
