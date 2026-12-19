```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I found what calls, reads or describes it, and checked whether the diff left any of it wrong.

## Per change, the set found

- **`Farm.AwaitsOwnRelease` (`lymnet/farmlisten/state.go:250-253`, JSON `awaits_own_release,omitempty`).**
  - Its only writer is `markBuildDown`.
  - Its only Go reader is `listenerLeaser.Farm` (`internal/gatecli/farmroute.go:124-125`), plus tests in `update_test.go` and `farm_test.go`.
  - `DownReason` (`state.go:160`), `relay.go:117` and `stampDownSince` don't need the flag.
  - The key is omitempty and the record is tolerant, so an older binary reading it is fine.
  - Covered.
- **`markBuildDown` gains an `awaitsOwn` argument (`update.go:333`).** It has three callers, all in `update.go` (56, 67, 233), and all were updated. No test calls it. Covered.
- **New `awaitsOwnRelease` (`update.go:241`).** It is called from `update` and `report`. Covered.
- **`farmRefusal.awaitsRelease` (`farmchoice.go:74`).** It is set only in `farmroute.go:124` and read only in `decideRoute` (`farmchoice.go:416`). The queue-refusal case (`farmroute.go:127`) leaves it false, which is the intended result. Covered.
- **`PeerStanding.AwaitsRelease` and `RouteFacts.ReleaseGate` (`lymnet/farmcore/route.go`).**
  - The only producer of the facts is `decideRoute` (`farmchoice.go:410-423`).
  - The weighing path's pin (`farmchoice.go:582`) and the RunBar's `FarmAsked` (`farmroute.go:216`) are only reached on RouteWeigh, which a RouteHere never reaches.
  - Covered.
- **Behaviour change: a farm-host release-gate call may now run on this machine.** These are everything that describes the `farm` host's meaning:
  - `docs/gate-farm.md:390-392`: updated.
  - `internal/gatecli/farmdoc.go:235-237`: updated.
  - `tools/deploy/doc.go:16`: updated.
  - `lymnet/farmlisten/doc.go:90-91`: updated.
  - `internal/gatecli/farmchoice.go:426`, the `farmPinned` doc: **not updated**.
  - `internal/beamsetting/beamsetting.go:137-139`, the `GateHostFarm` doc: **not updated**.
  - `internal/dobbyengine/template.yaml:15`, the shipped comment for the `gate_host` setting: **not updated**.
  - `pattern/PATTERN-gate-farm.md` says nothing on the farm host's fallback, so it is not affected.
- **New printed cause on RouteHere (`farmchoice.go:151-156`).** No test or doc asserts its wording. It names a gate.yaml key, so `PATTERN-config-key-names` applies (see finding 2).
- **Declared PATTERN changes.** The directive declares none. Nothing to check.
- **Commit message.** It has a single commit with a `Root-Cause:` trailer that names `farmcore.DecideRoute`'s bar, which the diff changes. It has no `Pattern-Departure:` or `Loosened-Check:` trailers. In `update_test.go` the dev-build subtest became a table row with the same assertions, so no check was loosened. Covered.

## Findings

1. **LOW · consistency · `internal/gatecli/farmchoice.go:426`**
   - Three descriptions of the `farm` host still say its runs never run on this machine. The diff now lets the release gate run here.
   - `farmPinned`'s doc reads "so its runs wait for a peer and never run here".
   - `beamsetting.go:137-139` reads "A tier run runs on this machine only when its tier cannot go to a farm".
   - `internal/dobbyengine/template.yaml:15` says the same ("and this machine only when the tier cannot go to a farm").
   - Evidence: those three lines, against `route.go:113` (`pinned := facts.FarmAsked && !awaitsOnlyTheRelease(facts)`).
   - Fix: add the release-gate exception to each, or reword `farmPinned`, since a pinned call can now run here.
2. **BLOCKING if the rule counts it, otherwise NIT · consistency · `internal/gatecli/farmchoice.go:154-155`**
   - The new message reads "the call runs the %s gate key" and fills it with the short name `gateslot.ReleaseGateKey`, which renders as `release`.
   - `PATTERN-config-key-names` asks for the full `<module>.<dotted path>` through the one key-name helper. `gateslot.ReleaseGateKeyName()` (`internal/gateslot/keynames.go:146`) exists, and the deploy's message already uses it (`tools/deploy/main.go:137`).
   - Mitigating precedent: `farmroute.go:261` also prints `gateslot.UpkeepGateKey` in short form, and that rule has its own test, which may already pass this.

Tool calls:
1. grep for writers and readers of `BuildDown` and `markBuildDown`, and for files using the new mark: callers of the changed signature were outside my context.
2. grep for docs saying the farm host never falls back: wording that describes the changed behaviour was outside my context.
3. Read of `beamsetting.go:128-145` and grep for `gate_host` docs: the setting's own docs were outside my context.
4. Read of `docs/gate-farm.md:222-240` and grep for other `GateHostFarm` users and wording: the host's other readers were outside my context.
5. Read of `farmroute.go:200-232` and `farmchoice.go:570-600`: to check whether other `FarmAsked` and pin paths needed the exception.
6. grep of `pattern/PATTERN-gate-farm.md` and the state field: to check whether the pattern background describes the host's fallback.

I created no throwaway repositories.
