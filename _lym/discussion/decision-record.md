# Decision record — farm-two-machine-builds

## Goal

Fault: two machines whose `lym` builds differ, paired with one farm, take turns swapping the farm's server binary,
and each machine's gate runs go to the farm only while its own build runs there.
Seen on 2026-12-14: the hub miqp on OSL46 paired with the farm on Septim, which Neve's hubs use;
its first `lym gate test --host farm` ran locally after the farm connection dropped three times,
with the lease refused as `the farm on septim takes no run of this hub: the farm runs lymfarm build 864791131161 and this hub's is build 18e26e08163b`.

Reproduce: start a farm server on build A and connect a hub listener whose `lymfarm` is build B;
the listener sends the farm build B, the farm restarts as it, and a hub on build A is refused runs until it swaps the binary back.

The change makes a production deploy on Neve the one source of the build every linked machine runs, signed and carried by the farm to each linked machine.

## Scope

In:

- A signed release from a production deploy on the machine that holds the release key: `lym`, `lymfarm` and the `ly` plugin.
- A release key on the deploy machine and a pinned public key on each receiving machine and on each farm.
- The farm storing the newest release it verified, swapping its own server to it, and offering it to every connected listener.
- A listener installing a verified release on its own machine, and pushing a newer verified release it holds to the farm.
- An end to every farm server swap, by the listener's update or by the start script, to a build that is no verified release.
- A static production build of `lym`.

Out:

- Peer farms, other kinds of work between machines and the peer approvals `lym-peer-mesh` describes.
- Any change to how creel or Slack link machines.
- A machine that holds neither a release key nor a pin: it deploys and runs as today, updated by hand.
- Dev builds (`deploy-dev`): never signed and never sent (D5).

## Decisions

### D1 — A production deploy on the key-holding machine signs a release

A production run of `tools/deploy/main.go` on a machine that holds a release key writes a release beside its install:
a manifest naming the commit, a serial, the platform (`GOOS`/`GOARCH`), the `ly` plugin's marketplace, name and version,
and the SHA-256 of `lym`, of `lymfarm` and of a tar of the plugin's tracked files,
with an ed25519 signature over the manifest from Go's standard `crypto/ed25519`.
The serial is the larger of the deploy's UTC time in nanoseconds and the last serial in the release directory plus one, so a clock set back still yields a higher serial.
The release lives in a directory under the per-user state dir, named by a `lymdirs` constant, holding the manifest, the signature and the plugin tar;
the two binaries are the installed files.
A machine holds a verified release when its manifest verifies and the installed `lym` and `lymfarm`, at `selfexec.LymBinary` and `selfexec.FarmBinary`, hash to the manifest's values;
a dev build or a later hand deploy therefore holds none.
A production deploy on a machine without a key deploys as today and writes no release.
The manifest, signing, verifying, installing and the plugin mirror live in one new package, `internal/lymrelease` (new), which `tools/deploy`, the listener and the farm call.

Rationale: a signature over the hashes lets any carrier, the farm and every receiver included, hold and pass on the release without being trusted;
the existing SHA-256 check (`farmserve.BuildID`) proves only that bytes arrived whole from the sender.

### D2 — Production `lym` is linked statically

The production build of `lym` keeps cgo for tree-sitter and links statically, with the `netgo` and `osusergo` tags and an external static link,
so a `lym` built on Neve runs on a linked machine whatever its C library.
`lymfarm` stays the static `CGO_ENABLED=0` build it is today.

Rationale: Neve's C library is glibc 2.43, newer than a stock distribution's, and today's dynamically linked `lym` needs the builder's glibc or newer.
Evidence, on Neve, Go 1.26.8, commit 0a0c9b06d: `CGO_ENABLED=1 go build -trimpath -tags netgo,osusergo -ldflags '-linkmode external -extldflags -static' ./cmd/lym`
finished in 35 s with no warning, `file` reported `statically linked`, `ldd` reported `not a dynamic executable`, and the binary ran `--help` and `machine --help`.
The deployed `lym` at `~/go/bin/lym` links `libc.so.6` dynamically.

### D3 — The release key and its pins

`lym machine release key` creates the machine's ed25519 release key if it has none and prints its public key;
the private key lives in the credential directory (`lymdirs.CredentialDirName`), which no tent may read.
`lym machine release trust <machine> <public key>` pins that key on a receiving machine, in a file of the per-user config directory beside `machine.json`, named by a `lymdirs` constant;
a later call replaces the pin and clears the refused serials (D6), and `lym machine release trust --clear` removes it.
Both verbs refuse to run in a tent, through `hubgeom.RefuseHubDaemonInTent` or its kind.
A machine that holds a key trusts its own public key without a pin.
A machine is linked when it holds a key or a pin.

Bound: the pin is the whole trust root of a receiving machine.
A session that could write the config directory outside a tent could replace it, but that session can already replace `lym` itself.

### D4 — The farm pins a key, verifies, stores, swaps and offers

The farm takes its pin over `farmwire` from the first connected listener of a linked machine while it holds none, and keeps it in its install directory.
A listener whose key or pin differs from the farm's is refused runs, with a down reason naming both keys.
Replacing the farm's pin takes `lym gate farm start --repin`, which an operator runs from a linked machine; nothing else replaces or clears it.

A listener whose machine holds a verified release with a serial above both the farm's running and pending release sends the farm the whole release:
manifest, signature, both binaries and the plugin tar.
Any linked machine holding such a release sends it, so a receiver carries a release on to a farm that lost it.
The farm verifies the release against its pin, checks each hash and the serial, keeps it as pending,
and swaps its server to the release's `lymfarm` through today's update path: wait for active runs, probe, keep the previous binary, restart.
The farm's Hello carries the serials of its running and pending release.
Once it runs the release's `lymfarm`, the farm offers that release to every connected listener whose build differs;
it offers no release whose `lymfarm` it does not run.
A release whose `lymfarm` fails the farm's probe, or that a start rolls back from, is dropped and its build recorded as refused in the farm's existing update record.
A release of another platform than the farm's is refused.

Bound: the pin on the farm guards against an accidental swap, the fault this task fixes, and against a release from an unpinned key;
it is no guard against a hostile paired machine, which can already replace the farm's server through the start script it runs as the farm user, and can repin.
The guard for a receiving machine's own user is its own pin (D3, D6).

### D5 — Only a verified, newer release changes the farm's server

A listener no longer sends its machine's `lymfarm` whenever the farm's build id differs from its own.
When they differ, it pushes per D4 or installs per D6; with neither possible, the farm is down for that hub,
the down reason names the two builds and which side lacks a verified release, and the gate call runs on its own machine as it does for any down farm.
The farm refuses an update that is not a verified release with a serial above its running and pending ones.
The start script `lym gate farm start` writes (`internal/gatecli/pair.go`) no longer replaces an installed server that runs a release:
while the farm holds a release, the script runs the installed server, or the previous one, and fetches nothing.
It still fetches the pairing's build or bootstraps a server when the farm holds no release, as today.
A farm that speaks the protocol before this change is sent the release's `lymfarm` through the old update frames, only by a listener that holds a verified release;
the restarted farm then takes its pin and the release per D4.
A Neve hub running a dev build holds no verified release, so its gate runs stay local while the farm runs the deployed build.

Rationale: a machine on another build takes no work from, and sends none to, a farm on the deployed build until it has installed that build.

### D6 — A listener installs a verified release on its own machine

When the farm offers a release, the listener installs it when the signature verifies against its machine's pin or own key,
the serial is at least the installed release's, the platform is this machine's,
and any of the installed `lym`, `lymfarm` or plugin tree differs from the manifest's hashes.
The listener runs outside every tent, so it can write the install directory and the plugin cache.
Under a machine-wide lock, so two hubs' listeners on one machine install once, and holding off its own drain's end until the lock is released, it:

1. writes the new `lym` to a temporary file beside `selfexec.LymBinary` and runs its probe, a `lym` subcommand that prints the build's commit and exits,
   bounded by the farm's update probe bound;
2. mirrors the plugin tar into the Claude Code plugin cache at the manifest's marketplace, name and version, skipping a plugin not installed, with the mirror `tools/deploy` uses;
3. renames the new `lymfarm` over the one beside `selfexec.FarmBinary`;
4. writes the release into this machine's release directory;
5. renames the new `lym` over the installed one, last.

A step that dies part way leaves a file whose hash differs from the manifest, so the next offer installs again.
It replaces nothing else: user and hub config, stencils, heddle layers, the credential directory and state outside the plugin's cache version directory stay as they are,
as a hand deploy leaves them today.
A hand deploy on a linked machine is replaced by the next release the farm offers, since every linked machine runs the one build.
After the install, `internal/selfexec` restarts the long-lived `lym` processes on the new binary, and the listener drains and ends, as for any replaced binary;
the next gate call starts a listener on the new build.
A failed probe of a verified release records its serial as refused until the pin changes or a higher serial arrives, writes a hub event and makes the farm's down reason name the cause;
a failed signature or platform check records nothing and is retried at the next offer.

### D7 — A deploy reaches the linked machines at once

After a signed deploy, `tools/deploy` runs the new `lym` to start the farm listener of each hub on this machine whose farm is on,
through the start that replaces a running listener once it records no active run, so a listener draining for the replaced binary does not hold the release back.
A start refused in a tent, or failing, is reported and the deploy still succeeds; the release then reaches the farm at the next gate call.
The farm offers the release to each connected listener once it runs the release's `lymfarm` (D4).

Bound: delivery rides the farm's connections alone.
A linked machine whose listener is not running gets the release when its next gate call starts the listener, before any lease;
the gate call during which its listener installs runs locally, as the listener drains.
A linked machine with no farm paired gets nothing and goes on by hand.

### D8 — The glossary names a release

The glossary gains a line: **release**: the signed build a production deploy on the machine holding the release key makes, which the farm carries to every linked machine. Never: package, bundle.
Its core line, for `internal/heddleengine/glossary-core.md`: release: the signed lym build a deploy sends to linked machines.

## Constraints

- Root cause, from the code: two paths swap the farm's server to a caller's `lymfarm` with no check of where it came from.
  `internal/farmlisten/update.go` sends the farm the `lymfarm` beside this hub's `lym` at each connection whose Hello names another build id,
  and the start script in `internal/gatecli/pair.go` fetches the pairing's build when the installed server is of another build and none runs.
  The farm takes any binary whose SHA-256 matches the hash the same sender named and runs one binary at a time, so two callers with different builds each swap it to their own.
- The build id stays the SHA-256 of the `lymfarm` file, which a release pins.
- `PATTERN-gate-farm`: the release and the pin travel only over `farmwire` between `farmlisten` and `farmserve`; the farm still dials out and never runs as root.
- `PATTERN-lym-files`: the release directory, the pin file, the refused-serial record and the install lock are named in `lymdirs`, the lock taken through the `lock` package.
- `PATTERN-child-processes`: the probe is started, logged and waited on through `internal/logger` and named through `selfexec`.
- Moving onto this build is one hand step per receiving machine: deploy it by hand there and run `lym machine release trust`;
  Neve's listener then updates the farm through the old update frames and the farm takes the pin and the release (D4, D5).

## Auto-mode assumptions

- The route: D4, D7.
- The farm's pin taken from the first linked listener: D4.
- The serial: D1.

## Open risks

- For the parent: D5 sends a Neve hub on a dev build to local gates while the farm runs the deployed release; confirm that dev work on Neve may lose the farm.
- OSL46's platform was not read from here; if it is not linux/amd64, no release from Neve reaches it (D6) and it stays on hand deploys.

## Acceptance criteria

- A test fails on the merge base and passes after the fix: a farm server started through `internal/testkit/lymbin/farm_linux.go` on build A,
  and a hub listener whose `lymfarm` is build B with no release, connects; the farm stays on build A, and the listener's down reason names both builds and that it holds no verified release.
  On the merge base the farm swaps to build B (D5). Tier 1.
- One broad test, tier 1, drives a release end to end with a test key: a listener holding a newer release pins the farm and pushes the release, the farm verifies and swaps (D4),
  then a second listener with the pin is offered it and installs `lym`, `lymfarm` and the plugin tree into its install and cache directories after the probe, and writes the release record (D1, D6);
  in the same test a release signed by another key, one with a lower serial, and a start of the farm by a listener without a release change nothing on the farm or the receiver (D4, D5).
- A `lymrelease` unit test, tier 0, signs and verifies a manifest, refuses a changed hash, another key and another platform,
  treats installed files that differ from the manifest as no verified release, and yields a higher serial after the clock goes back (D1, D6).
- A `tools/deploy` test, tier 0, holds that the production `lym` build command sets the static link flags and tags of D2.
- The `machinecli` tests, tier 0, hold that `lym machine release key` and `trust` refuse in a tent and that `trust` writes and clears the pin (D3).
- A `tools/deploy` test, tier 0, holds that a signed deploy starts the listener of each farm-on hub through the replacing start, and that a refused start leaves the deploy successful (D7).
- Review: `docs/gate-farm.md` states that the farm swaps its server only to a release verified against its pin, by update or by start, and that a mismatched hub without one runs its gates locally (D4, D5).
- Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry the release lines of D8.
- Review: the package doc of `internal/lymrelease` (new) states what an install replaces and keeps (D6).

## PATTERN changes

- `PATTERN-lym-release` — adds: Installing or relaying a lym build from another machine: only a release `lymrelease` verifies against the pinned deploy key, newer than the one held, carried over `farmwire` alone; a new lym is probed before it replaces the old; a farm swaps its server only to such a release.
