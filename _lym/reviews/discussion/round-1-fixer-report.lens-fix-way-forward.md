```yaml
lens: fix-way-forward
outcome: reported
```

The fix-way-forward lens checked whether each refusal, way forward and new step the fix added can be carried out from the state it names. It found 2 MEDIUM and 3 LOW findings.

**MEDIUM — D7, the replacing start.** Changed text: "otherwise leaves it to drain and returns without waiting; it then starts a listener on the new binary". When the old listener has active runs, the start cannot do both.
- A hub has one farm-listener role, and that listener holds the listen address and the SSH forward.
- Today's start waits in `awaitListenerDrain` before it starts a new listener for that reason (`internal/gatecli/pair.go:543-551`).
- So a new listener started beside a draining one has no address or forward to take. If the start returns without starting one, the sentence "it then starts a listener" is false for that branch.
- The text should say which branch applies: with no active run it ends the old listener and starts the new one; with active runs it returns, and the next gate call starts the listener.

**MEDIUM — D4, "Once the farm holds a release, `lymfarm.previous` holds only the `lymfarm` of an earlier verified release".** The removal is tied to "when the farm swaps to a release's `lymfarm`". On the migration path, the swap is done by the old farm code through the old update frames, and that code keeps the pre-change build as previous.
- The new `lymfarm` is then already running the release when it "takes its pin and the release per D4" (D5), so no swap under the new rule happens and nothing removes the pre-change previous.
- The start script's fallback over `$server` and `$previous` (`internal/gatecli/pair.go:756-760`) can then still run a non-release build, while the farm holds a release.
- The rule also needs to remove a previous that is no release when the farm first stores a release it already runs.

**LOW — D4/D5, recovery after a failed release with no earlier one kept.** The text says "its next start bootstraps the starting hub's build". That only makes progress when the starting hub's `lymfarm` differs from the failed one.
- Neve has the failed release installed, so its start fetches the same failed binary again. The last fetch in `startScriptRun` ignores the `refused` record (`pair.go:762-763`), the probe fails, and the script stops.
- Recovery needs either a start from a hub on another build or a newer deploy on Neve. The record names neither as the way forward, and the down reason gives the operator no step to take.

**LOW — D1, the refusal to sign.** Its way forward reads "start the hub's farm listener, then deploy again", but it names no command for starting the listener.
- That refused deploy is unsigned, so D7's restart does not run. The listener left running is the old one, now draining on the replaced binary.
- The step can be done (a gate call, or `lym gate farm pair`, starts the listener), but the refusal should name the verb.
- The deploy reads "a farm connected" from `farmlisten.State.Farms` (`internal/farmlisten/state.go:55-56`), which exists.

**LOW — D7, "recorded binary identity".** The listener state record has no binary-identity field (`internal/farmlisten/state.go:49-67` holds address, token digest, farms, queue, active runs and the like).
- A listener started before this change, which is the one running at the first signed deploy, records none.
- The record should say how the replacing start treats a missing identity, for example as different. Otherwise the first signed deploy's start cannot decide whether to replace the listener.

Tool calls:
- First grep: a search for the listener record's type name in `gatecli` and `farmlisten`. It found nothing, because the type has another name.
- Second grep: `internal/farmlisten/state.go`, to read the listener record's fields, which D1 relies on for "connected" and D7 for "binary identity". My context lacked that file.

I created no throwaway repositories.
