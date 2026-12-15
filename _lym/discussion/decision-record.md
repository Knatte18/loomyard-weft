## Goal

Let the farm pin a release key and swap its server only to a verified, newer release

Takes: release-sign-install's lymrelease API, farmwire Hello serial fields with the offer and fetch frames, and the listener's offer handling and install. The record's D4, D5 and D8 whole: the farm's pin taken from the first linked listener, the repin frame and lym gate farm start --repin, the listener's serial report and push and its refusal to push a refused serial, the farm's verify, pending store, swap through today's update path, Hello serials, offer and binary fetch, the refused records and the previous-binary rules with the start script's fallbacks; D5's end of the listener sending its lymfarm, the farm refusing an update that is no newer verified release, the start script running the installed or previous release and fetching nothing, the old-frames migration by a listener holding a verified release, and the down reasons naming the two builds or the dev build; D8's glossary lines.
Delivers: A farm that holds one pin and one stored release, swaps only to a verified newer release, offers it to every connected listener, and whose start script no longer replaces a server that runs a release; listeners that push a newer release, repin on lym gate farm start --repin and no longer send their lymfarm otherwise; the tier 1 tests of the record; docs/gate-farm.md stating the swap rule; the glossary release lines; PATTERN-lym-release in PATTERN.md and its background file.
Exports: farmwire's listener-serial, release push and repin frames: sent by farmlisten and read by farmserve in this part. The --repin flag of lym gate farm start: run by the operator and marking the listener in gatecli in this part. A lymfarm subcommand, if the start script needs one to write the refused record: run by the start script gatecli renders in this part.

## Scope

The part changes these packages:

- internal/farmserve (about 1250 changed lines)
- internal/farmlisten (about 350 changed lines)
- internal/farmwire (about 100 changed lines)
- internal/gatecli (about 400 changed lines)
- cmd/lymfarm (about 40 changed lines)
- docs (about 60 changed lines)
- internal/heddleengine (about 4 changed lines)
- pattern (about 44 changed lines)

## Decisions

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

### D8 — The glossary names a release

The glossary gains a line: **release**: the signed build a production deploy on the machine holding the release key makes, which the farm carries to every linked machine. Never: package, bundle.
Its core line, for `internal/heddleengine/glossary-core.md`: release: the signed lym build a deploy sends to linked machines.

### Added after Discussion (parent, 2026-12-14): Shorter PATTERN-lym-release line

Decision: The PATTERN-lym-release adds text is, verbatim: 'A lym from another machine installs only as a verified, newer release, probed before it replaces the running one.' It replaces the record's longer adds text; the background file keeps the detail.

Rationale: PATTERN.md has about 171 bytes of headroom, which the record's line with its link overruns; the rule fits about 100 bytes of text and loses nothing the background file does not hold.

### Added after Discussion (parent, 2026-12-14): The farm runs lym, not lymfarm

Decision: ea21839df retired cmd/lymfarm: the farm runs lym farm serve, and a release carries lym and the plugin alone. Read every lymfarm in this record as the farm's lym, its build id the SHA-256 of that lym, and both binaries as lym. The cmd/lymfarm changes go to the lym farm command instead.

Rationale: The record predates lym-farm-serve's landing, which removed the lymfarm binary the record names.

### Added after Discussion (parent, 2026-12-14): PATTERN-lym-release line, final

Decision: The PATTERN-lym-release adds text is, verbatim: 'Another machine's lym installs only as a verified, newer release, probed before it runs.' It replaces the shorter line added earlier today, which overran the headroom with its link.

Rationale: The planner measured the earlier line at 174 bytes with its link against 171 free; this text fits and keeps the link.

### Added after Discussion (parent, 2026-12-14): Withdraw the long PATTERN-lym-release bullet

Decision: Strike the declared PATTERN-lym-release adds bullet; the next entry declares it again with its final text.

Rationale: The declared text overruns PATTERN.md's headroom.

Withdraws: `PATTERN-lym-release`

### Added after Discussion (parent, 2026-12-14): Declare PATTERN-lym-release with its final text

Decision: PATTERN-lym-release adds, with its background link, the text: Another machine's lym installs only as a verified, newer release, probed before it runs.

Rationale: About 160 bytes with the link, inside the 171 bytes of headroom.

### Added after Discussion (parent, 2026-12-14): A probe printing another handshake version refuses nothing

Decision: Card 6 takes F1 (b): a probe that exits 0 but prints another version than $version records nothing and runs nothing; the script stops with the way forward 'a signed deploy whose lym speaks handshake version <n>'. Only a non-zero exit other than the machine exit reaches the refuse step, which runs through unlocked like the later move. While a server holds the lock, the script records nothing and execs the installed server's serve mode. Card 6 adds a TestStartScript subtest for this outcome.

Rationale: A hub of another handshake version, a dev hub included, must never swap a healthy farm release off; a version mismatch is no failed release.

### Added after Discussion (parent, 2026-12-14): A start with no binary able to run the refuse mode stops with a true way forward

Decision: F9 (a): keep D4's stop, but its way forward for this case reads 'remove the stored release, <install dir>/lym-release, on the farm machine as the farm user, then start the farm again'. The blocked-write wording stays only for a mode that ran and failed its write.

Rationale: The script never deletes a release on its own guess; the stop names the step that clears it.

### Added after Discussion (parent, 2026-12-14): The listener-without-release start is tested in TestStartScript

Decision: F17 (a): acceptance criterion 2's start of the farm by a listener without a release is covered by card 6's TestStartScript subtest, not the farmserve broad test.

Rationale: The start script is rendered by unexported gatecli code that no farmserve test reaches; the operator wants few broad tests over contorted ones.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - older-release-finishing-later-downgrades-farm (class design, severity MEDIUM, open in rounds 1)
  - repin-rejudges-only-repinning-connection (class design, severity MEDIUM, open in rounds 1)
  - second-holder-of-pending-release-refused-and-not-blocked (class design, severity MEDIUM, open in rounds 1)
  - stale-repin-mark-repins-farm-without-operator (class design, severity MEDIUM, open in rounds 1)
  - start-script-refuses-release-it-did-not-probe (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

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
- Review: `docs/gate-farm.md` states that the farm swaps its server only to a release verified against its pin, by update or by start, and that a mismatched hub without one runs its gates locally (D4, D5).
- Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry the release lines of D8.

## PATTERN changes
- `PATTERN-lym-release` — adds: Another machine's lym installs only as a verified, newer release, probed before it runs. — added after Discussion (parent, 2026-12-14)

