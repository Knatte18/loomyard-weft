# Sign a release at a production deploy and install a verified release on a receiving machine

`release-sign-install` · Task · feature, deploy, farm, gate, cwd, cli, quarry

Decision record: [Sketch](decision-release-sign-install.md)

Depends on: [`machine-setup-report`](design-machine-setup-report.md)

Filed from the Sketch `farm-two-machine-builds`.

Takes: The record's D1, D2, D3, D6 and D7 whole, bar the farm's side of each: the farm sending its running, pending and refused serials in its Hello and offering a release are D4 and built by farm-release-swap. D1 here: the manifest, the ed25519 signature, the plugin tree hash by git mode on the signer and by on-disk mode on the receiver, the serial with its release-directory and Hello-serial floors, the release directory, the deploy's refusal with an empty release directory and no hub record showing a connected farm, and the verified-release check over selfexec.LymBinary, selfexec.FarmBinary and the installed-plugins record. D2: the static production lym build in tools/deploy. D3: lym machine release key and trust, the pin file and the trusted-key rule. D6: the install condition, the machine-wide lock, steps 1 to 5 with the probe subcommand, the skip of a step whose target already matches, the refused-serial record and the down reason of a failed probe or a dev-stamped listener. D7: the listener's binary identity in its state record, the replacing start and the deploy calling it. Until farm-release-swap lands the listener keeps today's update path that sends its lymfarm.
Delivers: internal/lymrelease (new) with its package doc stating what an install replaces and keeps; lymdirs names for the release directory, the pin directory and file, the refused-serial record and the install lock; a production deploy on a key-holding machine that links lym statically, signs and writes a release, and starts each farm-on hub's listener through the replacing start; lym machine release key and trust; a lym probe subcommand that prints the build's commit and parses an embedded Go source through quarry; farmwire Hello fields for the farm's running, pending and refused serials and the offer and fetch frames; a listener that records the Hello serials and its binary identity, and installs an offered verified release; tools/deploy's package doc naming the release route.
Exports: lymrelease's manifest, Sign, serial and tree-hash functions and its release writer: called by tools/deploy in this part. lymrelease's plugin mirror, moved out of tools/deploy: called by tools/deploy and by lymrelease's install in this part. lymrelease's key and pin store and trusted-key rule: called by machinecli's release verbs and by the listener's install in this part. lymrelease's Verify, verified-release check, refused-serial record and Install: called by farmlisten's offer handling in this part, and by farmserve in farm-release-swap. The probe subcommand: run by lymrelease's install in this part. farmwire's Hello serial fields, offer and fetch frames: read and sent by farmlisten in this part, written and answered by farmserve in farm-release-swap. farmlisten's state-record Hello serials and binary identity: read by tools/deploy and gatecli's replacing start in this part. gatecli's replacing start: run by tools/deploy in this part.

The part changes these packages:

- internal/lymrelease (about 1600 changed lines)
- internal/lymdirs (about 30 changed lines)
- tools/deploy (about 450 changed lines)
- internal/machinecli (about 400 changed lines)
- internal/quarrycli (about 140 changed lines)
- internal/farmwire (about 120 changed lines)
- internal/farmlisten (about 650 changed lines)
- internal/gatecli (about 250 changed lines)
