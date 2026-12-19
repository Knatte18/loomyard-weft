---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: lymnet/farmcore/listener.go#ReplaceListener
    summary: The signed release never reaches the farm on the path this change opens, and the listener record keeps a stale AwaitsOwnRelease true after signing, because the listener the release gate call started is never replaced and re-runs report only on a farm Hello.
    fix: "Make the deploy's post-signing replace-listener end and restart a listener that still marks a held farm as awaiting its own release. In `lymnet/farmcore/listener.go` add a `ReplaceFacts` field `AwaitsOwnRelease bool` (documented as: the live listener records a farm that lacks only a release of this machine's own lym), and in `ReplaceListener` return `ReplaceEndAndStart` for a live listener that serves the config on the installed binary when `AwaitsOwnRelease` is set and `ActiveRuns == 0` (keep `ReplaceLeave` while runs are active). In `internal/gatecli/farm.go#decideListenerReplace`, set `facts.AwaitsOwnRelease` from the record `readListener` returns while live: true when any farm it holds has `AwaitsOwnRelease` (the record's top-level `Farms`; whether `farmlisten.State` also keeps farms per link was not verified, so check `State.For` at `lymnet/farmlisten/state.go:113` and cover every peer's farm). The fresh listener's Hello then runs `report`/`update` with the just-signed release held, which pushes it and recomputes the mark to false. Add a row to `TestReplaceListener` (`lymnet/farmcore/listener_test.go:140`) for a live, config-serving, same-binary listener with `AwaitsOwnRelease` set and no active runs, wanting `ReplaceEndAndStart`, and one with active runs wanting `ReplaceLeave`. Then correct `_lym/landing/summary.md`'s sentence that the deploy replaces each hub's listener and the new listener pushes the release, so it names this replacement."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go:154
    summary: The new RouteHere cause names the gate.yaml key by its short name through gateslot.ReleaseGateKey, against PATTERN-config-key-names, which asks for the full module-dotted name rendered by the key-name helper.
    fix: "In `placeTier`'s `RouteHere` case, render the key with `gateslot.ReleaseGateKeyName()` (exported, `internal/gateslot/keynames.go:146`; `farmchoice.go` already imports `gateslot`) in place of `gateslot.ReleaseGateKey`, for example `fmt.Sprintf(\"the call runs the %s gate, and every listed peer lacks only the release its pass lets this machine sign: %s\", gateslot.ReleaseGateKeyName(), cause)`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go:426
    summary: Three descriptions of the farm host still say its runs never run on this machine save for a tier that cannot go to a farm, though the diff now runs the release gate here.
    fix: "Add the release-gate exception to each: the `farmPinned` doc comment at `internal/gatecli/farmchoice.go:426` (it reads that its runs wait for a peer and never run here), the `GateHostFarm` doc at `internal/beamsetting/beamsetting.go:137-139`, and the `gate_host` comment's farm clause in `internal/dobbyengine/template.yaml:15`. Each gains that a call of the release gate key runs here while every listed peer lacks only the release of this machine's own lym."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: lymnet/farmlisten/update.go:233
    summary: In report's otherPin case the record stores AwaitsOwnRelease true beside a ReleaseDown pin cause, so the field breaks its own doc that BuildDown's one lack is the release.
    fix: "At `update.go:233`, pass `awaitsOwnRelease(machine, holds, manifest, own) && !otherPin && !refused` to `markBuildDown`, so a farm with a pin or refusal cause is never marked as lacking only the release. Routing is unchanged, since `listenerLeaser.Farm` already skips the build-down case while `ReleaseDown` is set."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way, though the diff adds the awaits_own_release key to the farm listener's state record, which the gate calls of another lym build read across a deploy.
    fix: "In `## Merge danger`, set the line to `**Door:** one-way`, since the listener state record's format changes and another binary reads it."
---

### [BLOCKING] The signed release never reaches the farm, and the mark goes stale

**Location:** `lymnet/farmcore/listener.go#ReplaceListener`, with `internal/gatecli/farm.go#decideListenerReplace`

**Issue:** This traces the first deploy of this change under `beam.gate_host: farm`:

1. The install drains the old listener (`tools/deploy/main.go:66`).
2. The deploy's `lym gate test --wait --gate release` runs `ensureFarmListener` at call start (`internal/gatecli/run.go:253`), and `startPendingListener` again while the farm-pinned call waits (`internal/gatecli/farmchoice.go:469`, since `noLocalCandidate()` holds when `farmPinned()`).
3. So a listener of the just-installed build greets the farm before anything is signed. Its `report`/`update` finds no held release of the installed lym and marks `BuildDown` with `AwaitsOwnRelease: true`.
4. `listenerLeaser.Farm` carries the mark, `DecideRoute` lets this machine in, and the gate runs here. That half works, the first deploy included.
5. After `writeRelease`, `startListeners` runs `replace-listener`. `ReplaceListener` returns `ReplaceStart` for a live listener on the installed binary that serves the config (`listener.go:124-125`). `ReplaceStart` "starts a listener only when none is live" (`listener.go:109`), and `startFarmListenerUnderStartLock` returns nil for it (`internal/gatecli/pair.go`).
6. `update`/`report` run only from `openChannels` on a farm's Hello (`lymnet/farmlisten/channel.go:92`). The farm sends a Hello only when it dials (`lymnet/farmserve/dial.go:365`), and it redials only after a lost connection.

The Goal's "then let the signed release reach the farm" therefore does not hold.
The farm keeps the old build, and every other farm-host call keeps failing until the connection happens to drop.
Meanwhile the record still says the farm awaits a release this machine has yet to sign.
So any later call of the release key, which anyone can make with `lym gate test --gate release`, falls back to this machine while nothing is unsigned.
The change description claims the replaced listener pushes the release, and the code does not bear that out on this path.
Under `auto` this did not arise before, since a call with a local candidate never ran `startPendingListener`.

### [BLOCKING] The RouteHere cause names the release gate key in short form

**Location:** `internal/gatecli/farmchoice.go:154`

**Issue:** `PATTERN-config-key-names` requires a message that names a config key to name it in full, rendered by the key-name helper.
The new cause prints `gateslot.ReleaseGateKey`, which renders as `release`.
`gateslot.ReleaseGateKeyName()` renders the full name of the same gate.yaml key, and the deploy's own refusal already uses it (`tools/deploy/main.go:137`).

### [LOW] The farm host's other descriptions still rule out running here

**Location:** `internal/gatecli/farmchoice.go:426`

**Issue:** The diff updates `farmdoc.go`, `docs/gate-farm.md`, `lymnet/farmlisten/doc.go` and `tools/deploy/doc.go`.
It leaves the `farmPinned` doc, the `GateHostFarm` doc in `internal/beamsetting/beamsetting.go:137-139` and the shipped `gate_host` comment in `internal/dobbyengine/template.yaml:15` saying a farm-host run stays off this machine.
`route.go:113` now lets a release gate call run here.

### [LOW] A pin-down farm is marked as lacking only the release

**Location:** `lymnet/farmlisten/update.go:233`

**Issue:** When the farm pins another key, `setPinDown` sets `ReleaseDown`, and the fall-through `markBuildDown` still writes `AwaitsOwnRelease` from `awaitsOwnRelease`, which ignores `otherPin` and `refused`.
The record then holds a flag whose doc (`state.go:250`) says BuildDown's one lack is the release, beside a second cause.
Routing is safe today only because the leaser skips that case while `ReleaseDown` is set.

### [LOW] The merge-danger door is called two-way over a record format change

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric marks a `two-way` call as a finding when the diff changes a record format another binary reads.
`Farm` gains `awaits_own_release` in the listener's state record.
Gate calls of whichever lym is installed read that record, and across a deploy that is another build than the listener's.
The key is `omitempty` and old readers tolerate it, but the rule turns on the format change itself.

## Rejected

- The affected-set lens hedged its key-name finding as BLOCKING or NIT. It is kept as BLOCKING (F2), since a constraint violation is BLOCKING whatever an older message of the same kind does.
- Focus question on the `listenerLeaser.Farm` switch order: a `ReleaseDown` cause runs ahead of the build-down case and leaves `awaitsRelease` false, so no other cause hides behind the mark. This is not a defect.
- Focus question on "every listed peer": `facts.Peers` holds the hub's live listed peers, and an expected, failed-to-start or pending peer is no `Refused` standing, so the call waits or fails as before. The docs' wording matches the code.
- Focus question on `placeTier` running a farm-host call here: `RouteHere` returns before the dependency, slot and weighing steps, as it does for any other local run, and each tier places on its own. No defect found.
- The `update_test.go` rows were checked against their names: the dev-build subtest kept its assertions as a row, and the new rows pin the mark on both farm kinds and its absence for a dev build, for a machine with no signing key and for a machine already on its release.
