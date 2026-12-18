# Deploy to a farm over a login that runs no lym, and swap back on failure

A farm user's SSH login used to run the farm's own `lym` as its forced command, and a new release reached the farm through that same `lym`.
A `lym` there that started but could not serve, or could not take the next release, left the caller no way in.
The release probe caught only a `lym` that failed to start.

Now the caller drives the update, and the farm's login runs no `lym` for it.

- The peer setup script writes a root-owned login script at `/usr/local/lib/lymfarm/login` and makes it the forced command of each peer's key (`lymnet/peerengine/login.go`, `setup.go`).
  The login serves the word `release-install` itself and hands every other word to `lym farm entry <peer>`.
- `release-install` reads a release on stdin and installs only one that the release key the farm machine trusts signed.
  It also checks the platform and the hash of the `lym` against the manifest.
  It stops the running farm server, keeps the installed `lym` and release as the previous ones, and puts the new ones in place last.
  It runs no `lym`, and it grants a peer's key nothing the key could not reach before.
  It takes a release of any serial, which lets the caller swap back to an older one.
  The signature check needs `openssl` on the farm machine.
- A caller's listener deploys its release to each farm-user peer it reaches over SSH (`lymnet/farmlisten/deploy.go`, `internal/gatecli/farmdeploy.go`).
  It installs through the login, starts the farm server as `lym gate farm start` does,
  and waits up to two minutes for the server to connect and report that release.
- When the check fails, the caller installs the release that last served on that farm machine, which it keeps, and starts the server on it.
  It posts the failed release and the swap back as one status line to the orch of its hub's prime,
  records a hub event, and sends that farm machine no release up to the failed one again.
  `lym gate status` names the failed release in the farm's build cause.
- The login does not check the plugin tar.
  The farm server does at its start, and now reports no running release when the tar differs from the manifest (`lymnet/farmserve/release.go`),
  so such a release fails the caller's check and is swapped back.

`docs/gate-farm.md` and `pattern/PATTERN-lym-release.md` describe the caller-driven update and the swap back.
`pattern/PATTERN-gate-farm.md` notes the new login.

## Design decisions

- The kept release lives in `peers/deploys/<peer>/` under the per-user lym state directory, shared by every hub on the machine.
  A deploy holds a lock there from its install to the end of its check, so two hubs deploy to one farm one at a time.
- A listener that ends during an install or a check leaves a pending record, and the next listener takes the check up.
- An install that fails otherwise starts the server and swaps back only when no server then connects.
- A caller keeps a release once the farm's server reports running it.
  Until then, and for a farm machine whose login does not serve `release-install` (a setup script that has not run since the login came),
  the caller pushes over the link as before.
- The login moved out of `lym farm entry`, so `serverLockLines` in `setup.go` is now shared by the server install script and the login.

## Check by hand

- A caller that keeps no release yet falls back to the link push, so a first deploy to a farm is not guarded by the swap back.
  The farm-side probe and restore guard it.
  Keeping a farm's running release that the caller does not hold is left as follow-up work.
  See `keepServed` in `lymnet/farmlisten/update.go` and the closing paragraphs of "Deploying to a farm-user machine over SSH" in `docs/gate-farm.md`.
- Run the peer setup script on a real farm machine and deploy once end to end.
  The tests drive the login script through `sh` and the farm server through a test sshd, not through a root-owned install under `/usr/local/lib`.

- The blast radius reaches beyond the deploy.
  The setup script writes the new login as the forced command of every peer key on a farm-user machine,
  so a defect there blocks every peer login on that machine, not only a deploy.
  The farm server's reported release also changes (`lymnet/farmserve/release.go`), which feeds every caller's check and push.

## Tests

`TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` now also deploys a release whose server starts but never connects,
and one whose plugin tar differs from its manifest; each swaps back to the kept release.
`TestAProbedReleaseIsInstalled` gains a case where the login refuses an unsigned release and one signed by another key, and keeps the old `lym`.

## Merge danger

**Door:** one-way
**Blast radius:** farm
