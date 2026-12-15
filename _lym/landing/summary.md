# Pin a release key on the farm; swap its server only to a newer release

A farm server used to swap to whatever `lym` a caller handed it.
Each listener sent its machine's `lym` at every connection whose Hello named another build id,
and the start script fetched the pairing's build when the installed server differed and none ran.
Two hubs on different builds therefore swapped the farm back and forth.
The farm now holds one pinned release key and one stored release, and swaps its server only to a release that verifies against the pin and has a higher serial than the one it runs or has pending.

## What changes

- **Pin.**
  The farm takes its pin over `farmwire` from the first connected listener of a linked machine while it holds none, and stores it in its install directory.
  A listener whose key or pin differs is refused runs, and the down reason names both keys.
  `lym gate farm start --repin` replaces the pin: it marks the hub's listener, which sends a repin frame naming its machine's trusted key.
  The flag refuses in a tent through `hubgeom.RefuseHubDaemonInTent`.
  A repin naming the pinned key changes nothing.
  A repin to another key drops a stored release that does not verify against the new pin and clears the refused records, so the farm offers nothing until a release signed by the new key arrives.
- **Push.**
  Each listener reports the serial of the verified release its machine holds, or none (`ReleaseHeld`).
  A listener holding a release above the farm's running and pending serials, and not named in the Hello as refused, pushes the manifest, signature, `lym` and plugin tar (`ReleasePush`, `ReleasePushChunk`).
  A listener holding a release the farm refused pushes nothing, and its down reason names the refusal and its cause.
- **Swap.**
  The farm verifies the pushed release against its pin, checks each hash and the serial, keeps it pending, and swaps through the existing update path: wait for active runs, probe, restart.
  A release of another platform is refused.
  A release whose `lym` fails the probe, or that a start rolls back from, is dropped and its build and serial recorded as refused in the farm's update record.
- **Offer.**
  Once the farm runs a release's `lym`, it offers that release (manifest and signature) to every connected listener whose machine holds no verified release of that serial.
  A listener that will install fetches `lym` and the plugin tar over the same connection.
  This replaces the build-id test for offering; the install condition of the receiving side still decides whether anything is written.
- **Listener without a release.**
  A listener no longer sends its `lym` as an update.
  When its build differs from the farm's and it neither pushes nor installs, the farm is down for that hub, and the down reason names both builds and which side lacks a verified release.
  A dev-stamped listener's reason names the dev build.
- **Previous binary.**
  Once the farm holds a release, `lymfarm.previous` holds only the `lym` of an earlier verified release, with its record in `lym-release.previous`.
  `restorePrevious` and the start script's fallback therefore bring back a release only.
- **Start script.**
  While the farm holds a release, the script runs the installed or previous server and fetches nothing.
  A failing installed release is recorded as refused and the script falls back to the previous release.
  With no previous release that passes, the farm holds no release from then on and the next start bootstraps the hub's build again, skipping a build the update record names as refused.
  A probe that exits 0 but prints another handshake version records nothing and stops with the way forward, a signed deploy whose `lym` speaks that version.
  A start with no binary able to run the refuse mode stops and names the stored release, `lym-release`, to remove as the farm user.
  While the farm holds no release, the script fetches or bootstraps as before.
- **Old farm.**
  A farm that predates these frames is sent the release's `lym` through the old update frames, and only by a listener that holds a verified release.
  The restarted farm then takes its pin and the release as above.
- **Other.**
  `docs/gate-farm.md` states the swap rule.
  The glossary gains **release** in `glossary.md` and `glossary-core.md`.
  `PATTERN-lym-release` is added to `PATTERN.md` with its background file.
  `lymdirs` names the new files and directories, and `internal/testkit/releasekit` gives tests a signed release and an installed-plugins record.

Closes nothing on the tracker.

## Design decisions

- The build id stays the SHA-256 of the farm's `lym`, which a release pins.
- The pin guards against an accidental swap and against a release from an unpinned key.
  It does not guard against a hostile paired machine, which can already replace the server through the start script it runs as the farm user.
  Any paired hub on a linked machine can repin, for the same reason.
- A hub on a build from before this change keeps its own start script, which fetches and installs its build whenever the installed server differs and no server holds the lock.
  This change cannot alter that script, so the swap stays possible until every paired machine runs this build.
  Moving onto it takes one hand step per receiving machine: deploy it there and run `lym machine release trust`.
  Every machine paired with the farm must run this build before the first signed deploy.
- A farm whose only release failed runs a build that is no verified release until a newer one arrives.
- The farm's release records and the install lock take a name from `lymdirs`, and the probe runs through `selfexec` and `internal/logger`.

## To check by hand

- Moving onto this build on a real farm and a real receiving machine was not run: the hand deploy, `lym machine release trust`, the old-frames migration and a first signed deploy.
- `lym gate farm start --repin` from a linked machine against a live farm that holds a release signed by the old key.
- Open findings from review:
  - `internal/farmserve/release.go:236` (`store`) and `receivePlugin` in `internal/farmserve/push.go`:
    the serial rule is checked when a push arrives, so a release that finishes later can replace a newer stored one.
  - `internal/farmlisten/repin.go:109` (`repinHeld`):
    a `--repin` naming the key the farm already pins leaves its mark, which can later repin the farm back over another machine's repin.
  - `internal/farmserve/push.go:113` (`pushRefusal`):
    a second holder of the release the farm is already taking is refused as not newer and is not asked again if the first push fails.
  - `internal/farmserve/connection.go:218` (`takeRepin`):
    a repin re-judges only the repinning connection, so old-key hubs keep their grants and new-key hubs stay refused until their connection drops.
  - `internal/gatecli/pair.go:813` (`startScriptRun`):
    the start script's refuse step can record a stored release as refused when the server that failed was not that release's `lym`, or when the previous binary is not the previous record's.

## Merge danger

**Door:** one-way
**Blast radius:** farm
