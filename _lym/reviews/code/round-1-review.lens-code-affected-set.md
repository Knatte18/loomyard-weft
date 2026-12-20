```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I found what reads or describes it and checked whether it is still right.

**Changes and what each one affects**

- **New constant `farmcore.ReleaseWait`** (`lymnet/farmcore/route.go:65-69`).
  - Read by `decideRoute` and `failPlacement` in `internal/gatecli/farmchoice.go`: covered.
  - Described in the `docs/gate-farm.md` deploy paragraph and in `farmdoc.go` (lines 239, 262, 292): covered.
  - `route_test.go` has no row for it. It is only a constant, and the rule stays in gatecli. Not needed.
- **New grace for a refusal whose one lack is this machine's own release** (`decideRoute`, `waitsOutRelease`).
  - `decideRoute` doc comment: covered.
  - `farmdoc.go` grace lines: covered.
  - `docs/gate-farm.md`: covered.
  - `placeTier` doc comment, `farmchoice.go` ~line 147: **not covered**. It still lists only the redial grace and `farmcore.FarmFirstWait` as the young-refusal bounds (finding 1).
  - `beamsetting.GateHostFarm` doc, `internal/beamsetting/beamsetting.go:136-141`: **not covered** (finding 2).
  - `PeerStanding` and `RouteFacts` comments: still accurate.
  - `listenerLeaser.Farm` doc in `farmroute.go`: still accurate.
  - `farmcore.ReplaceListener` doc in `listener.go`: not touched by this change.
  - `tools/deploy/doc.go:16`: it describes only the release gate's own route, which is unchanged. Still accurate.
  - `lymnet/farmlisten/doc.go:15`: about the lost-farm redial only. Still accurate.
- **New `failPlacement` cause suffix about the stuck deploy.**
  - No test asserts `failPlacement` text for a peer that waited for the release. None is needed: the message is prose for its reader.
  - No doc quotes the text.
  - The `failPlacement` doc comment is updated.
- **Changed test row** in `internal/gatecli/farm_test.go` `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused`.
  - The old assertion, verify → `RouteFail` for a cause an hour old, is kept as the `time.Hour` row. Nothing is loosened.
- **Repository rules.**
  - The diff edits neither `PATTERN.md` nor `pattern/`, and the directive declares no PATTERN changes. Nothing to check there.
  - PATTERN-daemon-wakeups keep-warm cap: the new wait of up to 30 minutes runs inside a gate call. The capped front and detached runner already bound how long an agent blocks, and the wait still wakes once a second. Covered.
  - PATTERN-network-module: farmcore gains only a stdlib `time` constant. Covered.
  - PATTERN-file-length: `farmchoice.go` is 841 lines, under 1000. Covered.
- **Commit message.**
  - Its `Root-Cause:` trailer names the grace `decideRoute` gave a refusal for lack of this machine's own release, which is the code the diff changes. Covered.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed.

**Findings**

1. **LOW, consistency** — `internal/gatecli/farmchoice.go`, `placeTier` doc comment (~line 147).
   - Summary: the comment "So does a refusal no older than the redial grace, or an update's or deploy's no older than farmcore.FarmFirstWait." still lists only those two bounds. It now leaves out the `farmcore.ReleaseWait` bound for a lack of only this machine's own release. A reader of `placeTier` sees a wrong wait contract.
   - Evidence: `internal/gatecli/farmchoice.go` placeTier doc, compared with the `decideRoute` doc at line 398 and the `waitsOutRelease` grace at lines 416-418.
2. **LOW, consistency** — `internal/beamsetting/beamsetting.go:136-141`, `GateHostFarm` doc.
   - Summary: it still says the farm host "waits for a peer expected to dial and fails when none is". It does not say that a farm-host call now also waits, up to `farmcore.ReleaseWait`, for a peer that lacks only this machine's own release. Its two run-here cases are still right. The fix is one line naming the release wait.
   - Evidence: `internal/beamsetting/beamsetting.go:137-141`.

**Tool calls**

1. Grep across the repo for docs and code that describe the release-lack and redial-grace behaviour. My context had only the files in the diff.
2. Grep of `beamsetting.go`, `farmcore/listener.go`, the route tests and `tools/deploy/doc.go`, to read what the first search turned up.
3. Read of `beamsetting.go:130-148`, `listener.go:110-135` and the release mentions in `pattern/PATTERN-gate-farm.md`. I needed their full text to judge each one.

I created no throwaway repositories.
