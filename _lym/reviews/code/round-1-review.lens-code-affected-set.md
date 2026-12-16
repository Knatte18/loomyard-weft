```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what reads it and check whether the diff kept it correct.

**Per change: the affected set I found, and whether it is covered**
- **Farm mode `watch`** (`farmwire.WatchMode`, `cmd/lym/farm.go`): the unknown-mode message, the `runFarm` doc, the `docs/overview.md` farm.go row and the gate-farm "Watching" section are all updated. The script test asserts the command line (`internal/gatecli/farm_test.go`). PATTERN-cli-cobra's farm-modes text gives no list to update. Covered.
- **New file `internal/farmserve/installedrelease.go`** (an unbounded wait): it is added to `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go`, and `PATTERN-daemon-wakeups.md` gains a bullet. Covered.
- **`lym farm watch`'s own loop**: it runs through `internal/statuspane/pane.go`, which the wakeups test already lists (`daemonwakeups_test.go:62`). Covered.
- **Status directory names in lymdirs** (`FarmStatusDir`, `OwnFarmStatusDirName`, `FarmStatusRecordName`): used by the writer, `StatusDirs`, the own-user options, the setup script and its integration test. `lymdirs/doc.go`, PATTERN-lym-files, gate-farm.md and farmserve `doc.go` are updated. Covered.
- **The record is not written through `internal/state`**: PATTERN-lym-files gains an exception line. PATTERN-tolerant-records holds, since `ReadPeerRuns` refuses no unknown key. Covered.
- **The record as a new on-disk format with a sole reader** (`farmserve.ReadPeerRuns`): `pattern/PATTERN-sole-parsers.md` lists the sibling farm records but not this one. Not covered (NIT below).
- **Runners mask the status directory** (`serve.go` Masks): PATTERN-gate-farm gains a clause naming the two tests, and both tests assert the mask. Covered.
- **Release offers now wait instead of being dropped** (farmlisten `claimOffer`/`nextOffer`): farmlisten `doc.go`, the `release_test.go` helper comment and PATTERN-lym-release are updated. No other "is dropped" text remains in internal/, docs/ or pattern/. Covered.
- **Own-user server takes the release its machine installed**: farmserve `doc.go`, the gate-farm.md own-user section and PATTERN-lym-release are updated; the new tier1 test holds it. Covered.
- **New refusal text in `update.go` `begin`**: it names its way forward, so PATTERN-refusal-way-forward is met. Covered.
- **New field `hubview.Hub.ReadPeerRuns`**: both builders in `viewcli/hubs.go` set it, and hubview `doc.go` is updated. Covered.
- **New imports**: viewcli now uses farmserve and peerengine, and the PATTERN-cli-cobra viewcli line is updated. gatecli's new `hubregistry` import has no list in cli-cobra to update. Covered.
- **Farm panel peers** (`FarmFacts.Peers`/`PeersCause`, `farm.html`): `docs/hub-view.md` gains the panel line and the Farm section text, and hubview `doc.go`, the `farm.go` header and the `Render` doc are updated. The two-row (compact) tile is described in two places, and neither is updated (LOW below).
- **`gate-runs` peer group** (`gateruns.html`, `gateruns.go`): the `docs/hub-view.md` table row and the progress section are updated, and the template's empty test now covers peer rows. Covered.
- **Farm setup script step 9** (`farmssh.go`): `farmdoc.go`, the gate-farm.md step list and the script test's placeholders and text are updated. Covered.
- **Peer setup script makes the status directory** (`peerengine/setup.go`): peerengine `doc.go`, the gate-farm.md peer-setup paragraph and `setup_integration_test.go` are updated. Covered.
- **Glossary**: `glossary-core.md` gains **peer**. `glossary.md` already held **peer** and **farm** (`internal/heddleengine/glossary.md:56-57`), so the summary's claim holds. Covered.
- **Commit messages and departures**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".

**Findings**
1. LOW · consistency · `internal/hubview/farm.go:149` and `docs/hub-view.md:189`
   - The two-row tile is still described as "the state, the farm switch and one line per machine". `templates/farm.html` (diff 010, lines 12–20) renders a peer line (`<b>name</b> peer`) in compact mode too, so both descriptions omit the peers the compact tile now shows.
   - Evidence: the `farm.go:149` comment, the `hub-view.md:189` table cell, and the `farm.html` `{{- if not $.Compact}}` placement.
2. NIT · consistency · `pattern/PATTERN-sole-parsers.md:21-25`
   - The new on-disk status record `peer-runs.json`, with its sole reader `farmserve.ReadPeerRuns` and sole writer `WritePeerRuns`, is not added to the formats list, beside the farm listener's state record and the other farm records already listed there.

Tool calls:
1. grep for leftover "is dropped" wording, `farm entry` mode listings, the gatecli and viewcli import rules, the sole-parsers farm entries and the own-user directory mentions: the manifest held none of these call sites.
2. Read of `PATTERN-sole-parsers.md`'s head, the cli-cobra farm lines, hub-view import rules and the tests naming the watch mode: needed to decide whether the new format and mode had rule documents to update.
3. grep for `lym farm` mode lists in the docs, the statuspane entry in the wakeups test, and "tile of two rows" in `farm.go` and `hub-view.md`: needed to check the stale compact-tile text and the wakeups coverage.

No throwaway repositories were created.
