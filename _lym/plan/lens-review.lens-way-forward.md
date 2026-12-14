```yaml
lens: way-forward
outcome: reported
```

Way-forward lens: for each refusal, stop, reset and recovery step the plan adds, I checked whether the next step it names can succeed from the state it leaves. Four findings, three of them MEDIUM.

1. **MEDIUM** — Card 10, `replaceFarmListener`'s "ordinary start" branch. The deploy can block on active gate runs, which contradicts D7 ("The deploy does not wait on active gate runs") and the card's own claim "It never waits on an active run".
   - Evidence: the "ordinary start" goes through `internal/gatecli#startFarmListener`. In that function, a live listener whose address, token or forward differs from the config and that has `ActiveRuns > 0` is waited out through `awaitListenerDrain`. That loop polls `farmlisten.Held` until the listener ends (`internal/gatecli/pair.go`, the `if record.ActiveRuns > 0 { awaitListenerDrain … }` branch, and `#awaitListenerDrain`).
   - `farmcore.ReplaceListener` decides "ordinary start" whenever the recorded digest equals the installed one, whatever the address, token or forward. So a deploy that meets a changed address or token with a run in flight waits for that run to end.
   - Fix: on that path, start without waiting (leave the listener to drain and return), or add the address/token/forward mismatch to `ReplaceFacts` so it decides "leave".

2. **MEDIUM** — Card 9, the fetch and spool before `Install`. A stalled fetch has no next step, and it can hold off the drain for good.
   - Evidence: the card says "hub counts an install under way, and drainWhen waits for it to end before it calls stop" and "A later offer while one install is under way is dropped".
   - Only a dropped connection ends the spool. A farm that stops sending `FrameReleaseChunk` while the connection stays up (heartbeats keep it alive, `internal/farmwire/doc.go` heartbeat paragraph) leaves the install counted forever. Every later offer is then dropped, and `drainWhen` never calls stop, so the listener never ends on a replaced binary.
   - The card also names no outcome for a chunk whose offset or part is wrong ("checking each chunk's offset").
   - Fix:
     - Count only the `Install` call, which holds the lock, toward the drain wait.
     - Bound the fetch with a timeout.
     - On a bad chunk, abandon the spool so the next offer fetches again.

3. **MEDIUM** — Card 9, the dev and refused down reasons. The way forward D6 requires can be erased, so the hub's gate runs go back to the farm before a newer signed deploy passes the probe.
   - Evidence: `offer` marks the farm down through `hub.markDown`. But `internal/farmlisten#hub.control` overwrites `held.farm.Down` with every `FrameProvisionState`'s `state.Down` (`internal/farmlisten/accept.go:156`, `held.farm.Provisioned, held.farm.Down = state.Ready, state.Down`). `hub.update` overwrites it with its build-mismatch cause too.
   - A ProvisionState that arrives after the offer, with `Down` empty, clears the "newer signed deploy" and "dev build" causes, and `DownReason` then reports the farm up.
   - Fix: keep the release verdict's cause in a field of its own that `control` does not overwrite, and have `DownReason` read it.

4. **LOW** — Card 9, an `Install` error other than `*ProbeError` (lock, mirror, rename or `WriteRelease`). The card names no handling and no next step.
   - Only `*ProbeError` gets a down reason and an event. Any other failure is silent in the state record. Its retry comes only at the farm's next offer, which on one held connection may never come until the connection drops.
   - Fix: log it, name in the Intent that the next connection's offer retries it (`Holds` stays false), and say whether the farm is marked down meanwhile.

Refusals that progress:
- Card 5: `key` refused under a pin of another key, way forward `trust --clear` (then `key` succeeds).
- Card 5: tent refusals, way forward a shell outside any agent session.
- Card 5: a key that does not parse, way forward the form `key` prints.
- Card 8: the refused serial, cleared by a higher serial or a pin change.
- Card 8: a death part way through the install, retried by the next offer (`Holds` is false, and the serial is not below the release directory's).
- Card 8: the dev verdict, way forward a production deploy.
- Card 10: "leave", way forward the next gate call after the drain.
- Card 12: the empty-directory refusal, way forward `lym gate farm pair`, then deploy again. A pair alone may not connect a farm whose server is not running, but that is the record's own wording.

Further tool calls: none.
