```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break every bound, guard, ordering promise and claim about existing code in the round-2 decision record.

**Claims attacked**

- D4: the start refuses a cache value that is a link, and a link that resolves to a directory is still bounded by the tent's grants. **Broken** (finding 1).
- D4: only a start that carries its hub's tent settings looks in the cache, and no other hub's start reaches it. **Held.** `~/.cache` lies in the private home, and the only grant is `${agent_cache}` for the start's own hub.
- D4: a Codex session writes only its own hub's cache. **Held** for a tented Codex session. Prepare adds the root that `lymdirs` builds only while tenting is on, and the tenter grant covers only the own hub's cache.
- D4: the bound on what a session can plant in the cache and who follows it. **Broken in part** (finding 2).
- D10: lym's refusal names the missing layer and `shuttle.tenting`. **Broken** for a layer lost after approval (finding 3).
- D10: a nested start counts `namespaces` and `proc` as the outer start's, and a non-tenter sandbox gets that sandbox's namespaces. **Held**, pinned in the Constraints.
- D10: a copy approved without `required: true` starts without the layer, and lym does not refuse it. **Held** as stated.
- D9: a hub's first cold restore past `session_bytes` is refused. **Held.** The estimate is conservative, since the tunnel also carries TLS bytes. A C# hub may also be refused, which the general sentence of the bound covers.
- D13: the copy, the deploy on each machine and the approval on each machine. **Held.**
  - A machine without the deploy is held back by the ordering.
  - A machine not yet approved is refused by tenter.
  - lym's check reads the tracked `_tenter` file, which reaches every machine with the Bolt checkout.
- D6:
  - Resolving the `PATH` and dropping an entry that resolves nowhere: **held**.
  - Rebuilding the pane line on revival: **held**, since `reviveLine` rewraps it with a fresh confinement.
  - The bound on an entry the pane shell adds later: **held**.
  - The bound that the npmrc probe refuses every hub's tented starts: **held**.
- D2: `startTempDir` takes the caller's `TMPDIR` only when it lies directly under lym's temp root. **Held**, because tenter's nested `TMPDIR` is not directly under `/tmp/lym-&lt;uid&gt;`.
- D5: a host-path setting is set only when its path exists, in a nested start too. **Held**, because the outer grant makes the path visible inside.
- D5: a tent setting overrides a session setting of the same name. **Held**, as long as the tent value is set inside the confinement through `Confinement.Env`.
- D7 and D11 bounds: **held**.

**Findings**

1. **MEDIUM, design.** `_lym/discussion/decision-record.md:67` and `:79-80` (D4).
   - **Summary:** a session can steer lym into creating directories on the host, outside every tent, and D4's own text contradicts itself on links.
   - **Counterexample:**
     1. A session in hub H replaces `{agent_cache}/nuget` with a link to `~/.config/autostart`.
     2. On the next launch, `createGoCachesAhead` creates each tent-setting value under the cache from the new source before Prepare. It runs `os.MkdirAll` on the host, which follows the link, so a directory such as `http-cache` appears under the link's target. A failure there is only logged.
     3. The same host-side creation runs in the start's resolution, and D4 does not say whether it comes before the link refusal.
   - **Why this breaks the bound:** the claim "one that resolves to a directory takes the tool's writes there, where the tent's grants still bound them" does not hold for lym's own creation, which no tent bounds.
   - **The contradiction:** "refuses a start whose value is a link" contradicts the line saying such a subdirectory takes the tool's writes.
   - **Evidence:**
     - `internal/tenting/grantssections.go:117`: `os.MkdirAll`, which follows links.
     - `internal/shuttleengine/tenter.go:655-666`: `createGoCachesAhead` logs a failure and refuses nothing.
     - The record's D4 text, lines 67 and 79-80.

2. **MEDIUM, design.** `_lym/discussion/decision-record.md:74-76` (D4 Bound).
   - **Summary:** the bound does not say that a planted Go test-result entry in the hub's `GOCACHE` makes a later gate in that hub pass code whose tests fail.
   - **Why it reaches the gate:**
     - The gate's tier commands run `go test` without `-count=1`, so Go's test-result cache is consulted.
     - Under D5, host-started tented code runs, the gate included, take `GOCACHE` from the per-hub agent cache.
   - **Effect:** one run's session can forge a pass that lets wrong code land. The bound names build-cache entries but states only feed and program consequences.
   - **Evidence:**
     - `_bolt/_lym/config/gate.yaml:9,20,33`: `GOFLAGS` has no `-count=1`.
     - Record D5 at line 86: tent settings reach host-started code runs.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:162-163` (D10).
   - **Summary:** on a machine that loses a layer after approval, the new way forward never appears.
   - **Why:**
     - tenter checks the approval before it checks `required`.
     - A layer that was enforced at approval and is missing now is refused by `approval.Check` with the line "tenter: &lt;layer&gt; was enforced when config … was approved and is missing now; run tenter approve" (`ErrLayerDropped`).
     - That line is not the `required: true` line `refusedStart` recognises, so the operator gets the approval way forward.
   - **Effect:** only after a re-approval does the next start reach the `required` line. This is the likely case on Neve, where `namespaces` was once found missing.
   - **What D10 needs:** it must also recognise the layer-dropped line, or state this bound.
   - **Evidence:**
     - tenter v0.13.0 `internal/approval/check.go:55-63`.
     - tenter v0.12.0 `cli/command.go:561` (`approval.Check`) comes before `:570-571` (`required`); v0.13.0 has the same order with the line at `:573`.

No throwaway repositories were created.

**Tool calls**

1. tenter v0.13.0 `approval.Check` (failed path): the manifest had only `command.go`, not what `approval.Check` refuses on a missing layer.
2. tenter v0.13.0 `internal/approval/check.go` layer handling: same reason, at the right path.
3. `_bolt/_lym/config/gate.yaml` `GOFLAGS`, and the `MkdirAll` and `EvalSymlinks` sites in `internal/tenting`: I needed whether the gate uses Go's test cache and whether cache creation follows links.
