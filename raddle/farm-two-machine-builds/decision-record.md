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
- An end to every farm server swap, by the listener's update or by the start script, to a build that is no verified release,
  once every machine paired with the farm runs this build and the farm holds a release it runs (D4, D5).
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
the SHA-256 of `lym` and of `lymfarm`, and the plugin tree hash,
with an ed25519 signature over the manifest from Go's standard `crypto/ed25519`.
The plugin tree hash is the SHA-256 of a canonical listing of the plugin's tracked files:
one line per file, sorted by relative path, holding its git file mode, one of 100644, 100755 or 120000, and its content's SHA-256,
with no on-disk permission bits, mtime, uid or gid.
The signer takes each mode from the tracked file's git mode.
A receiver computes the same listing over the plugin's cache version directory, mapping each file to a git mode:
a symlink to 120000, a regular file with the owner's execute bit to 100755, any other regular file to 100644.
So an unpacked tree compares with the manifest whatever its timestamps, owner or the umask it was written under.
The serial is the larger of the deploy's UTC time in nanoseconds and the last serial in the release directory plus one, so a clock set back still yields a higher serial.
When the release directory holds no release, as on a first signed deploy or after the directory is lost,
the deploy also signs above the highest serial a farm's Hello names.
The listener records those serials in its per-hub state record, a field new to it,
and the deploy reads the record of each hub on this machine whose farm is on.
A connected farm whose Hello names no serial, as a farm from before this change does, counts as connected with none.
With the release directory empty and no hub's record showing a connected farm, the deploy refuses to sign, names that cause,
and gives the way forward: run `lym gate farm pair` in a hub whose farm is on, which starts its listener, then deploy again;
the deploy still installs on this machine and writes no release.
That listener only records the farm's Hello serials, since a machine that trusts its own release key never installs an offered release (D6).
The release lives in a directory under the per-user state dir, named by a `lymdirs` constant, holding the manifest, the signature and a tar of the plugin's tracked files, which carries the tree;
the two binaries are the installed files.
A machine holds a verified release when its manifest verifies, the installed `lym` and `lymfarm`, at `selfexec.LymBinary` and `selfexec.FarmBinary`, hash to the manifest's values,
and the plugin, when Claude Code's installed-plugins record names it at the manifest's marketplace, name and version, matches the plugin tree hash.
`lymrelease` names that record's path through a constant, and the plugin mirror never writes it.
A plugin the record does not name counts as matching, so a skipped plugin leaves the release verified.
A plugin the record names whose cache version directory is missing or differs does not match,
so a mirror that died between removing and recreating that directory is mirrored again at the next offer.
A dev build or a later hand deploy changes the installed binaries, so the machine then holds none.
A production deploy on a machine without a key deploys as today and writes no release.
The manifest, signing, verifying, installing and the plugin mirror live in one new package, `internal/lymrelease` (new), which `tools/deploy`, the listener and the farm call.

Rationale: a signature over the hashes lets any carrier, the farm and every receiver included, hold and pass on the release without being trusted;
the existing SHA-256 check (`farmserve.BuildID`) proves only that bytes arrived whole from the sender.

### D2 — Production `lym` is linked statically

The production build of `lym` keeps cgo for tree-sitter and links statically, with the `netgo` and `osusergo` tags and an external static link,
so a `lym` built on Neve runs on a linked machine whatever its C library.
`lymfarm` stays the static `CGO_ENABLED=0` build it is today.

Rationale: Neve's C library is glibc 2.43, newer than a stock distribution's, and today's dynamically linked `lym` needs the builder's glibc or newer.
OSL46, the linked machine of the fault, runs Linux with a kernel older than 7.1, per the board entry `tenting-na-without-landlock`;
its architecture was not read from Neve.
Evidence, on Neve, Go 1.26.8, commit 0a0c9b06d: `CGO_ENABLED=1 go build -trimpath -tags netgo,osusergo -ldflags '-linkmode external -extldflags -static' ./cmd/lym`
finished in 35 s with no warning, `file` reported `statically linked`, `ldd` reported `not a dynamic executable`, and the binary ran `--help` and `machine --help`.
That run reached neither quarry's tree-sitter parse, the reason `lym` keeps cgo, nor another distribution's userland:
that the static binary parses on an older userland is not yet observed.
Neve has no container tool to observe it, so D6's install probe guards it on each receiver, and a Review criterion takes the check.
The deployed `lym` at `~/go/bin/lym` links `libc.so.6` dynamically.

### D3 — The release key and its pins

`lym machine release key` creates the machine's ed25519 release key if it has none and prints its public key;
the private key lives in the credential directory (`lymdirs.CredentialDirName`), which no tent may read.
It refuses on a machine that holds a pin of another key, naming `lym machine release trust --clear` as the way forward.
`lym machine release trust <machine> <public key>` pins that key on a receiving machine, in a file of a directory under the per-user lym state directory (`standalonestate.UserStateDir`),
named by a `lymdirs` constant, beside the release directory (D1);
a later call replaces the pin and clears the refused serials (D6), and `lym machine release trust --clear` removes it.
Both verbs refuse to run in a tent, through `hubgeom.RefuseHubDaemonInTent` or its kind.
A machine that holds a pin trusts only the pinned key, even when it also holds a release key;
a machine that holds a key and no pin trusts its own public key.
A machine is linked when it holds a key or a pin.

Bound: the pin is the whole trust root of a receiving machine.
A tented session cannot write it: a confined session's start refuses a write grant to the per-user state directory (`tentGuards`, `internal/shuttleengine/tenterreach.go`).
A session outside a tent could replace it, but that session can already replace `lym` itself.
A machine with neither a key nor a pin can still create a key and become a signer:
only machines that pin its key accept its releases, and its listener can take the pin of a farm that holds none (D4).

### D4 — The farm pins a key, verifies, stores, swaps and offers

The farm takes its pin over `farmwire` from the first connected listener of a linked machine while it holds none, and keeps it in its install directory.
A listener whose key or pin differs from the farm's is refused runs, with a down reason naming both keys.
Replacing the farm's pin takes `lym gate farm start --repin`, which an operator runs from a linked machine; nothing else replaces or clears it.
`--repin` refuses in a tent through `hubgeom.RefuseHubDaemonInTent` whether or not a listener is live.
The start marks the hub's listener to send a repin frame over `farmwire` naming its machine's trusted public key (D3),
and the farm replaces its pin only from that frame, on a connection of a hub whose token it holds.
A repin frame naming the key the farm already pins changes nothing: the farm keeps its stored release and its refused records.
A repin to another key drops a stored release that does not verify against the new pin and clears the farm's refused records,
so the farm offers nothing until a release signed by the new key arrives.

Each listener tells the farm over `farmwire` the serial of the verified release its machine holds, or none when it holds none.
A listener whose machine holds a verified release with a serial above both the farm's running and pending release,
and that the farm's Hello does not name as refused, sends the farm the whole release:
manifest, signature, both binaries and the plugin tar.
A listener holding a release whose serial the farm names as refused pushes nothing, and its down reason names the refusal and its cause.
Any linked machine holding such a release sends it, so a receiver carries a release on to a farm that lost it.
The farm verifies the release against its pin, checks each hash and the serial, keeps it as pending,
and swaps its server to the release's `lymfarm` through today's update path: wait for active runs, probe, restart.
The farm's Hello carries the serials of its running and pending release and of each release it refused whose serial is above the running one.
Once it runs the release's `lymfarm`, the farm offers that release to every connected listener whose machine holds no verified release of that serial;
this replaces the build-id test for offering, and D6's install condition decides whether anything is written.
The offer carries the manifest and signature alone; a listener that will install asks the farm for both binaries and the plugin tar over the same connection,
so a listener that declines, such as a dev-stamped one or one of another platform, costs the farm one manifest per connection.
It offers no release whose `lymfarm` it does not run.
A release whose `lymfarm` fails the farm's probe, or that a start rolls back from, is dropped and its build and serial recorded as refused in the farm's existing update record.
A release of another platform than the farm's is refused.

Once the farm holds a release, `lymfarm.previous` holds only the `lymfarm` of an earlier verified release:
when the farm swaps to a release's `lymfarm` it keeps the one it ran as previous, with that release's record, only when it ran a verified release, and otherwise removes the previous binary.
When the farm first stores a release it already runs, as after the old-frames migration of D5, it removes a previous binary that is no earlier release's `lymfarm`.
At a swapped start's first connection, `updater.connected` (`internal/farmserve/update.go`) keeps the previous binary when it is an earlier release's `lymfarm`,
and removes it otherwise, as today.
So `restorePrevious` and the start script's fallback over the installed and previous server (`internal/gatecli/pair.go` `startScriptRun`) bring back only a release,
and the farm then holds that earlier release again.
A start script that falls back to the previous server makes the earlier release the stored one before it runs it,
and records the failed release's build and serial as refused, so its holders do not push it again;
when it cannot write that record, it runs nothing and stops with the way forward:
free the install directory of whatever blocks the write, then start the farm again.
A swapped start whose probes fail with no previous binary records the release's build and serial as refused and drops the stored release before it exits.
A start script whose probe of the installed release fails for a cause other than the machine, with no previous server to fall back to,
records the failed release's build and serial as refused, drops it, and then treats the farm as holding no release;
when it cannot write that record, it stops as a fallback that cannot write it does.
When the release's `lymfarm` fails and no earlier release is kept, the farm drops the failed release and holds none,
so its next start bootstraps the starting hub's build as D5 describes for a farm without a release,
skipping a build the farm's update record names as refused,
and the first linked listener holding a newer release pushes it as above.
When the starting hub's build is the refused one, the script stops with the way forward:
a newer signed deploy on the key-holding machine, whose start then bootstraps its new `lymfarm`.

Bound: the pin on the farm guards against an accidental swap, the fault this task fixes, and against a release from an unpinned key;
it is no guard against a hostile paired machine, which can already replace the farm's server through the start script it runs as the farm user.
Any paired hub on a linked machine can repin, as it can already replace the server through its start script.
The guard for a receiving machine's own user is its own pin (D3, D6).
A farm whose only release failed runs a build that is no verified release until a newer release arrives.

### D5 — Only a verified, newer release changes a farm that holds a release

A listener no longer sends its machine's `lymfarm` whenever the farm's build id differs from its own.
When they differ, it pushes per D4 or installs per D6; with neither possible, the farm is down for that hub,
the down reason names the two builds and which side lacks a verified release, and the gate call runs on its own machine as it does for any down farm.
The farm refuses an update that is not a verified release with a serial above its running and pending ones.
The start script `lym gate farm start` writes (`internal/gatecli/pair.go`) no longer replaces an installed server that runs a release:
while the farm holds a release, the script runs the installed server, or the previous one, and fetches nothing,
except as D4 states for an installed release whose probe fails.
It still fetches the pairing's build or bootstraps a server when the farm holds no release, as today.
A farm that speaks the protocol before this change is sent the release's `lymfarm` through the old update frames, only by a listener that holds a verified release;
the restarted farm then takes its pin and the release per D4.
A hub on a build from before this change keeps its own start script, since each start rewrites `start-<hub>` on the farm from the starting hub's `lym`
(`internal/gatecli/farmssh.go` `renderFarmStartProgram`):
that script fetches and installs its hub's build whenever the installed server differs, the farm's update record does not name that build as refused,
and no server holds the lock, such as after a farm reboot.
This build cannot change that script, so the swap stays possible until every paired machine runs this build;
the migration constraint orders the hand steps to bound it.
A listener whose `lym` is dev-stamped neither installs nor pushes (D6), and its down reason names the dev build,
so a Neve hub running a dev build has its gate runs stay local while the farm runs the deployed build.

Rationale: a machine on another build takes no work from, and sends none to, a farm on the deployed build until it has installed that build.

### D6 — A listener installs a verified release on its own machine

When the farm offers a release, the listener installs it when the signature verifies against its machine's trusted key (D3),
the serial is at least the installed release's, the platform is this machine's,
its own `lym` is production-stamped (`Channel` in `internal/buildinfo`, which `tools/deploy` sets to production or dev),
the trusted key is not the machine's own release key, since a machine that trusts its own key is the signer and never installs an offered release,
and the installed `lym` or `lymfarm` differs from the manifest's hash, or the plugin does not match its tree hash as D1 defines.
A plugin the installed-plugins record (D1) does not name is left out of the condition.
A dev-stamped listener neither installs nor pushes, and its down reason names the dev build.
The listener runs outside every tent, so it can write the install directory and the plugin cache.
Under a machine-wide lock, so two hubs' listeners on one machine install once, and holding off its own drain's end until the lock is released, it:

1. writes the new `lym` to a temporary file beside `selfexec.LymBinary` and runs its probe, bounded by the farm's update probe bound:
   a `lym` subcommand that prints the build's commit, parses a small Go source the binary carries through quarry's tree-sitter grammars,
   and fails unless that parse yields the expected table of contents,
   so a `lym` that cannot parse on this machine's userland fails the probe and leaves the old `lym` in place;
2. mirrors the plugin tar into the Claude Code plugin cache at the manifest's marketplace, name and version,
   skipping a plugin the installed-plugins record does not name, with the mirror `tools/deploy` uses;
3. renames the new `lymfarm` over the one beside `selfexec.FarmBinary`;
4. writes the release into this machine's release directory;
5. renames the new `lym` over the installed one, last.

A step whose target already hashes to the manifest's value is skipped, so a binary with matching bytes is never renamed again.
A step that dies part way leaves a file whose hash differs from the manifest, so the machine holds no verified release of that serial and the next offer installs again.
It replaces nothing else: user and hub config, stencils, heddle layers, the credential directory and state outside the plugin's cache version directory stay as they are,
as a hand deploy leaves them today.
A hand deploy on a receiving machine is replaced by the next release the farm offers, since every linked machine runs the one build;
on the signing machine the next signed deploy replaces it.
After the install, `internal/selfexec` restarts the long-lived `lym` processes on the new binary, and the listener drains and ends, as for any replaced binary;
the next gate call starts a listener on the new build.
A failed probe of a verified release records its serial as refused, in a record in the pin's directory (D3), until the pin changes or a higher serial arrives,
writes a hub event and makes the farm's down reason name the cause and the way forward:
a newer signed deploy whose `lym` passes the probe on this machine, until which its gate runs stay on its own machine (D5);
a failed signature or platform check records nothing and is retried at the next offer.

### D7 — A deploy reaches the linked machines at once

After a signed deploy, `tools/deploy` runs the new `lym` to start the farm listener of each hub on this machine whose farm is on, through a replacing start, which is new.
Today's start returns while a live listener matches the address, token and forward.
The listener records its binary's identity in its state record at start, a field new to it, and a record without one counts as differing.
For a live listener whose recorded binary identity differs from the installed `lym`, the replacing start
ends it through `runproc` and starts a listener on the new binary when it records no active run;
otherwise it leaves the old listener to drain, since that listener holds the hub's listen address and forward until it ends,
and returns without starting one, so the next gate call starts the listener on the new binary.
The deploy does not wait on active gate runs.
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

- Root cause, from the code: three paths swap the farm's server to a caller's `lymfarm` with no check of where it came from.
  `internal/farmlisten/update.go` sends the farm the `lymfarm` beside this hub's `lym` at each connection whose Hello names another build id,
  and the start script in `internal/gatecli/pair.go` fetches the pairing's build when the installed server is of another build and none runs.
  The third is that same start script as a hub on a build from before this change wrote it, which this change cannot reach;
  the migration order below bounds it (D5).
  The farm takes any binary whose SHA-256 matches the hash the same sender named and runs one binary at a time, so two callers with different builds each swap it to their own.
- The build id stays the SHA-256 of the `lymfarm` file, which a release pins.
- `PATTERN-gate-farm`: the release and the pin travel only over `farmwire` between `farmlisten` and `farmserve`; the farm still dials out and never runs as root.
- `PATTERN-lym-files`: the release directory, the pin file, the refused-serial record and the install lock are named in `lymdirs`, the lock taken through the `lock` package.
- `PATTERN-child-processes`: the probe is started, logged and waited on through `internal/logger` and named through `selfexec`.
- Moving onto this build is one hand step per receiving machine: deploy it by hand there and run `lym machine release trust`;
  Neve's listener then updates the farm through the old update frames and the farm takes the pin and the release (D4, D5).
  Every machine paired with the farm runs this build before Neve's first signed deploy:
  a receiving machine through its hand step, and a machine with neither a key nor a pin through a hand deploy of this build,
  so no hub's start script from before this change remains to swap the farm once it holds a release;
  until then, the farm alternates between builds as it does today.

## Auto-mode assumptions

- The route: D4, D7.
- The farm's pin taken from the first linked listener: D4.
- The serial: D1.

## Open risks

- OSL46's architecture was not read from Neve; if it is not amd64, no release from Neve reaches it (D6) and it stays on hand deploys.
- The static `lym`'s tree-sitter parse on another userland is not yet observed; D6's install probe guards it, so a receiver where it fails keeps its old `lym`
and runs its gates on its own machine until a signed deploy passes the probe there (D2, D6).

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - non-release-previous-lymfarm-runs (class design, severity MEDIUM, open in rounds 1, 2)
  - repin-carrier-bound-and-state-unstated (class design, severity MEDIUM, open in rounds 1, 2)
  - static-lym-cgo-path-unproven (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- A test fails on the merge base and passes after the fix: a farm server started through `internal/testkit/lymbin/farm_linux.go` on build A,
  and a hub listener whose `lymfarm` is build B with no release, connects; the farm stays on build A, and the listener's down reason names both builds and that it holds no verified release.
  On the merge base the farm swaps to build B (D5). Tier 1.
- One broad test, tier 1, drives a release end to end with a test key, building each listener's `lym` stamped production: a listener holding a newer release pins the farm and pushes the release, the farm verifies and swaps (D4),
  then a second listener, run with credential and state directories of its own holding only the pin and an installed-plugins record naming the plugin, is offered it and installs `lym`, `lymfarm` and the plugin tree into its install and cache directories after the probe, and writes the release record (D1, D6);
  a receiver whose `lymfarm` already matches but whose `lym` differs is offered the release and installs it (D4, D6);
  in the same test a release signed by another key, one with a lower serial, and a start of the farm by a listener without a release change nothing on the farm or the receiver (D4, D5);
  a release the farm refused is not pushed again (D4);
  and a repin drops the stored release signed by the old key, so the farm offers nothing until a release signed by the new key arrives (D4).
- A `lymrelease` unit test, tier 0, signs and verifies a manifest, refuses a changed hash, another key and another platform,
  treats installed files that differ from the manifest as no verified release, and yields a higher serial after the clock goes back (D1, D6);
  a tree with a skipped plugin, and a tree mirrored once, both count as installed, the mirrored tree also when written under a umask other than the signer's;
  a plugin the installed-plugins record names whose cache version directory is missing counts as not matching (D1, D6).
- A `tools/deploy` test, tier 0, holds that the production `lym` build command sets the static link flags and tags of D2.
- The `machinecli` tests, tier 0, hold that `lym machine release key` and `trust` refuse in a tent, that `key` refuses on a machine holding a pin of another key,
  and that `trust` writes and clears the pin (D3).
- A `tools/deploy` test, tier 0, holds that a signed deploy starts the listener of each farm-on hub through the replacing start,
  that a live listener on the old binary with no active run is replaced, and that a refused start leaves the deploy successful (D7).
- Review: the statically linked production `lym` runs `lym quarry toc` on a Go source file of a repository checkout mounted inside a container of an older distribution's userland,
  run from that checkout, and prints that file's table of contents;
  the change description names the command, the image and the output observed (D2).
- Review: `docs/gate-farm.md` states that the farm swaps its server only to a release verified against its pin, by update or by start, and that a mismatched hub without one runs its gates locally (D4, D5).
- Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry the release lines of D8.
- Review: the package doc of `internal/lymrelease` (new) states what an install replaces and keeps (D6).
- Review: the package doc of `tools/deploy` states that a signed production deploy also writes a release that linked machines install through their farm listener,
  and no longer claims it is the only install route or that each machine deploys on its own (D6).

## PATTERN changes

- `PATTERN-lym-release` — adds: Installing or relaying a lym build from another machine: only a release `lymrelease` verifies against the pinned key, newer than the one held, over `farmwire` alone; a new lym is probed before it replaces the old; a farm holding a release swaps only to such a release.
