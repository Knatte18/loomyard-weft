## Goal

Sign a release at a production deploy and install a verified release on a receiving machine

Takes: The record's D1, D2, D3, D6 and D7 whole, bar the farm's side of each: the farm sending its running, pending and refused serials in its Hello and offering a release are D4 and built by farm-release-swap. D1 here: the manifest, the ed25519 signature, the plugin tree hash by git mode on the signer and by on-disk mode on the receiver, the serial with its release-directory and Hello-serial floors, the release directory, the deploy's refusal with an empty release directory and no hub record showing a connected farm, and the verified-release check over selfexec.LymBinary, selfexec.FarmBinary and the installed-plugins record. D2: the static production lym build in tools/deploy. D3: lym machine release key and trust, the pin file and the trusted-key rule. D6: the install condition, the machine-wide lock, steps 1 to 5 with the probe subcommand, the skip of a step whose target already matches, the refused-serial record and the down reason of a failed probe or a dev-stamped listener. D7: the listener's binary identity in its state record, the replacing start and the deploy calling it. Until farm-release-swap lands the listener keeps today's update path that sends its lymfarm.
Delivers: internal/lymrelease (new) with its package doc stating what an install replaces and keeps; lymdirs names for the release directory, the pin directory and file, the refused-serial record and the install lock; a production deploy on a key-holding machine that links lym statically, signs and writes a release, and starts each farm-on hub's listener through the replacing start; lym machine release key and trust; a lym probe subcommand that prints the build's commit and parses an embedded Go source through quarry; farmwire Hello fields for the farm's running, pending and refused serials and the offer and fetch frames; a listener that records the Hello serials and its binary identity, and installs an offered verified release; tools/deploy's package doc naming the release route.
Exports: lymrelease's manifest, Sign, serial and tree-hash functions and its release writer: called by tools/deploy in this part. lymrelease's plugin mirror, moved out of tools/deploy: called by tools/deploy and by lymrelease's install in this part. lymrelease's key and pin store and trusted-key rule: called by machinecli's release verbs and by the listener's install in this part. lymrelease's Verify, verified-release check, refused-serial record and Install: called by farmlisten's offer handling in this part, and by farmserve in farm-release-swap. The probe subcommand: run by lymrelease's install in this part. farmwire's Hello serial fields, offer and fetch frames: read and sent by farmlisten in this part, written and answered by farmserve in farm-release-swap. farmlisten's state-record Hello serials and binary identity: read by tools/deploy and gatecli's replacing start in this part. gatecli's replacing start: run by tools/deploy in this part.

## Scope

The part changes these packages:

- internal/lymrelease (about 1600 changed lines)
- internal/lymdirs (about 30 changed lines)
- tools/deploy (about 450 changed lines)
- internal/machinecli (about 400 changed lines)
- internal/quarrycli (about 140 changed lines)
- internal/farmwire (about 120 changed lines)
- internal/farmlisten (about 650 changed lines)
- internal/gatecli (about 250 changed lines)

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

### Added after Discussion (parent, 2026-12-14): D2's container check runs off the run

Decision: Card 11 drops its container paragraph: Neve has no container tool and none is installed for this run. The operator runs D2's container check later, on a machine with a container tool or on a receiving machine's older userland, and the change description names the command and image to run; the result is recorded through the parent.

Rationale: Plan-Burler-Fix F3: a card the implementer cannot carry out on Neve stalls the run; installing a container tool widens what the machine runs and is the operator's call.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - signed-commit-not-checked-against-built-stamp (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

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
- Review: the package doc of `internal/lymrelease` (new) states what an install replaces and keeps (D6).
- Review: the package doc of `tools/deploy` states that a signed production deploy also writes a release that linked machines install through their farm listener,
  and no longer claims it is the only install route or that each machine deploys on its own (D6).
