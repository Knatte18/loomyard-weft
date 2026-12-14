---
format: 5
approved: true
language: go
---

# Plan: Let the farm pin a release key and swap its server only to a verified, newer release

Today three paths swap the gate farm's server to whatever build a caller has, with no check of where it came from.
The listener sends its own `lym` to any farm of another build; the start script fetches the pairing's build; and an old hub's start script does the same.
This plan makes the farm pin a release key from the first linked listener, take a new server only as a pushed release that verifies against that pin and is newer than the one it runs, and offer the release it runs to every listener that lacks it.
The listener stops sending its own `lym`, and pushes, installs or names why the farm is down; the start script stops replacing a server that runs a release; and `lym gate farm start --repin` replaces the pin.
Docs, glossary and PATTERN state the rule.

## Card Index

1 — release-wire-names — name the push, held-report and repin frames, the Hello's release fields and the farm's release paths
2 — listener-reports-and-pushes — the listener reports its release, pushes a verified newer one, and names both builds when nothing moves
3 — farm-pin-and-records — the farm pins a key, keeps its stored and previous release and its refused releases, and takes a repin
4 — farm-takes-pushed-release — the farm swaps only to a pushed release verified against its pin, and refuses every other update
5 — farm-offers-release — the farm offers its running release and sends its parts, with the broad end-to-end test
6 — start-script-keeps-release — the start script runs the installed or previous release and fetches nothing while the farm holds one
7 — repin-from-start — `lym gate farm start --repin` marks the listener, which sends the farm a repin
8 — release-docs-and-pattern — docs, glossary release lines, PATTERN-lym-release and its background file
9 — refuse-waiting-leases — a lease relayed before the farm's down cause is recorded is refused, so its gate call runs on its own machine

## Shared Decisions

- **The farm server is `lym` now.**
  The commit that retired `cmd/lymfarm` (`ea21839df`, after the Discussion) made the farm serve as `lym farm serve`.
  A release now carries `lym` and the plugin tar alone.
  So every mention of the release's `lymfarm` in the record reads as the release's `lym`, and "both binaries" as `lym`.
  The record's `cmd/lymfarm` scope and its Exports' `lymfarm` subcommand are `cmd/lym`'s farm modes, where card 6 adds `lym farm refuse-release`.
  `lymfarm.previous` keeps its file name (`lymdirs.FarmPreviousServerName`).
- **Acceptance criterion 2's matching-server receiver.** With one binary, a receiver whose farm server matches but whose `lym` differs cannot occur.
  Card 5's step 3 drives the nearest case the record's intent names: a receiver whose `lym` already equals the farm's but whose machine holds no verified release (its plugin differs and its release directory is empty).
  It is offered the release and installs it.
- **How a listener tells the farm apart.** A farm of this build sets the Hello's `Releases`.
  A listener sends `ReleaseHeld`, a push or a repin only to such a farm.
  To a farm whose Hello lacks it, a farm of a build before this change, it sends the old update frames only when its machine holds a verified release (D5's migration).
  Fake farm ends in existing tests send no `Releases` and so see no new frame.
- **The push's frame order.** A push is a `ReleasePush`, then the plugin tar in `FrameReleasePushChunk` frames, then `lym` in `UpdateChunk` frames.
  So the farm's existing updater receives the binary, and its hold, probe, swap and restart are today's update path (D4).
  A push of the release whose `lym` the farm already runs (D5's migration) sends no `lym` chunks, and the farm stores it at its checked last plugin chunk.
  A farm that already runs that release stores nothing and closes the connection.
- **Whom the farm offers to.** The farm offers its running release to a listener whose held serial is below it, none included.
  It offers at the listener's report, and again to each connected listener when it stores a release.
  A listener holding a newer release is offered nothing, so its push or the farm's refusal keeps deciding its down reason.
- **Old update frames reach no farm of this build.** A farm of this build refuses every `UpdateRequest` of another build.
  D5 refuses every update that is no verified release, and a hub on a build before this change keeps its own start script, as the record's migration constraint bounds.
- **The repin.** `--repin` leaves a mark in the hub's farm directory and asks a live listener over its unix socket.
  The listener sends the repin at once to a held farm and at each later connection until a Hello names its key as the pin.
  The farm closes the repinning connection after a key change, so that listener reports and pushes again under the new pin.
- **The start script's record of a failed release.** Bash cannot safely rewrite the JSON update record, so the script records a refused release through `lym farm refuse-release`.
  The installed binary whose probe failed runs it, since the mode runs no start probe; the previous server runs it when the installed one cannot.
  The record is so written before anything runs or is fetched, and a failed write stops the script with D4's way forward.
  A probe that passes but prints another handshake version is no failed release: the script records nothing and runs nothing.
  A previous release the script falls back to is put back at the installed path, as `restorePrevious` does, so a later start never refuses it in the failed one's place.
- **Farm release paths.** The farm's pin and stored release reuse `lymrelease.Dirs` with the install directory as its state directory.
  The install lock lies in the install directory itself, beside the release directory, which a promotion renames.
  The previous release's record and the repin mark get `lymdirs` names of their own (card 1).
- **Tier0 budget.** The cards' tier0 estimates sum to about 4.5 seconds of the 60:
  card 1 under 0.1, card 2 about 2.1, card 3 about 1.1, card 4 under 0.5, card 7 under 0.7.
- **PATTERN.md headroom.** `PATTERN.md` is 15393 bytes and its headroom line (`pattern.HeadroomBytes`) is 15564, which leaves 171 bytes.
  The record's original `PATTERN-lym-release` text overran it, so the parent recorded a final shorter `adds` text after the Discussion.
  Card 8's line with its link is 166 bytes, and the background file holds the detail the short rule leaves out.

## PATTERN changes

- `PATTERN-lym-release` — adds: Another machine's lym installs only as a verified, newer release, probed before it runs.
