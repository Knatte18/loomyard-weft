# Card 8 — release-docs-and-pattern

**Create:**
- `pattern/PATTERN-lym-release.md`

**Edit:**
- `docs/gate-farm.md`
- `docs/overview.md`
- `PATTERN.md`

**Extends:**
- `internal/heddleengine/glossary.md`
- `internal/heddleengine/glossary-core.md`

**After:**
- `5-farm-offers-release`
- `6-start-script-keeps-release`
- `7-repin-from-start`

**Intent:**
Write the swap rule where readers find it, the glossary's release lines (D8), and the new PATTERN entry with its background file.

`docs/gate-farm.md`:
- The `## Pairing` paragraph on the start script (the lines on fetching the hub's build and `lymfarm.previous`) says this:
  while the farm holds a release, a start runs the installed release or the previous one and fetches nothing.
  An installed release whose probe fails falls back to the previous release after the failed one is recorded as refused.
  A probe that prints another handshake version is no such failure: the start records nothing and stops.
  The hub's build is fetched only while the farm holds no release, and never a build the farm refused.
- The `## What the farm installs itself` paragraph on updating its own server says an update swaps the server only to a release verified against the farm's pin and newer than the one it runs.
  It says a start fetches another build only while the farm holds no release, and that build is neither verified nor newer (D5).
  It names where the pin comes from (the first linked listener) and `lym gate farm start --repin`.
  It says a hub whose build differs and that holds no verified release runs its gates locally, with a down reason naming both builds (acceptance criterion 3).
  Its sentence on a farm that still runs the separate `lymfarm` program goes, since such a farm now moves only through a listener that holds a verified release.

`docs/overview.md`'s farm passage (its sentences that the listener sends a farm of another build the hub's own `lym` and that the start script fetches the hub's build) says the same swap rule in one or two sentences and points to `docs/gate-farm.md`.

`internal/heddleengine/glossary.md` gains, after `farm`:
`- **release**: the signed build a production deploy on the machine holding the release key makes, which the farm carries to every linked machine. Never: package, bundle.`
`internal/heddleengine/glossary-core.md` gains, after `landing`: `- **release**: the signed lym build a deploy sends to linked machines.`
Neither glossary is checked by a test; the review reads them (acceptance criterion 4).

`PATTERN.md` gains, under `## Processes and waits`, after `PATTERN-daemon-wakeups`, the declared entry's whole line:

```
- `PATTERN-lym-release` — Another machine's lym installs only as a verified, newer release, probed before it runs. — [background](pattern/PATTERN-lym-release.md)
```

The line is 166 bytes, within the 171 the headroom leaves, as the parent's final decision on it records; the card makes no other change to `PATTERN.md`.

`pattern/PATTERN-lym-release.md` follows `pattern/PATTERN-gate-farm.md`'s shape: a title, a summary paragraph, a `Rule:` line repeating the entry's rule text, and one bullet per clause naming what holds it.
The clauses carry the detail the short rule leaves to its background file:
- Only a release `lymrelease` verifies against the pinned key: `lymrelease`'s install tests and `TestFarmReleaseRecords` (`internal/farmserve`) hold it.
- Newer than the one held: `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` (`internal/farmserve`) holds it, with `lymrelease`'s decide tests on the receiver.
- Over `farmwire` alone: `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` (`internal/farmlisten`) and the broad farmserve test hold it; the start script fetching nothing while a release is held is `TestStartScript`'s.
- A new lym is probed before it replaces the old: `TestAProbedReleaseIsInstalled` (`internal/farmlisten`) and `TestUpdate` (`internal/farmserve`) hold it.
- A farm holding a release swaps only to such a release: `TestUpdate`'s `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` and the broad farmserve test hold it.
A short section names what stays outside the rule:
- a hub on a build before this change keeps its own start script;
- a hostile paired machine can still replace the server as the farm user (D4's bound, D5);
- a farm that holds no release takes the starting hub's build, probed but neither verified nor newer (D5);
- a farm of a build before this change installs the release's `lym` from the old update frames without verifying it (D5).

**ImpactSummary:** prose only: two docs pages, two glossary lines, one PATTERN entry line and its new background file; no code or test changes.

**Commit:** 8: State the farm's release swap rule in docs, glossary and PATTERN
