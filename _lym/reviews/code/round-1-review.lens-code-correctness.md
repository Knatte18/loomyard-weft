```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`refuseCaller`, orch or external caller, any slug:** `refuseOutsideOwnReach` returns nil, so the call passes and `sandbox` is never called. Correct.
- **`refuseCaller`, an agent on its own pair** (`slug == c.slug`, not empty): returns nil and `sandbox` is never called. Correct.
- **`refuseCaller`, an agent of the hub itself, hub-wide (`slug == ""`):**
  - The own-reach rule refuses it.
  - `RunMayWrite` reads `target` as the hub's own shortname.
  - `Permits` hits `name.Shortname == target` and returns false and nil before it reads any list.
  - The plain refusal is returned. Correct: the call stays refused on its own hub, and the error branch cannot be reached.
- **Same call when the hub's Bolt shortname cannot be read:** `target` is "", so `Permits` returns false and nil, and the plain refusal is returned. Correct.
- **`refuseCaller`, a strand name that does not parse:** `callerOf` gives `{agent:true}`, the own-reach rule refuses it, and `Permits` fails to parse it and returns false and nil. The plain refusal is returned. Correct.
- **`refuseCaller`, a run of hub `own` that lists nothing, hub-wide resume:** `recordedSandboxes` loads the default config and gets an empty list. `Permits` returns false, so the plain refusal ("ask your parent session") is returned. Correct; the test asserts it.
- **`refuseCaller`, a run of `own` that lists `tst`, where the record holds `tst` at `hubPath`:** permitted, nil returned. Correct.
- **`refuseCaller`, the record holds the listed hub at another path:** `RunMayWrite` returns an error, which is wrapped into the "cannot be settled" refusal. Correct: the error is not swallowed.
- **`refuseCaller`, a run of a hub missing from the machine record:** `Lookup` fails with "creel: no hub with the shortname … recorded; way forward: run lym creel inbox …". That is wrapped into the "pause: … cannot be settled: …; way forward: …" text, so the message carries two "way forward" clauses. It is still a refusal with its cause named. Correct in effect; the wording is cosmetic.
- **`refuseCaller`, a beam's orch whose `underBeam` read fails** (`pairUnderBeam` gets an error from `ResolveWorktree` or `OrchChain`):
  - `refuseOutsideOwnReach` returns the operational error "read whether … works under the beam …; way forward: re-run the verb".
  - `refuseCaller` treats that error as an ordinary refusal and goes on to call `sandbox`.
  - If `sandbox` returns false, the original read error is returned. Correct.
  - If `sandbox` errors, the read error is dropped, and the message says "the call is outside the caller's own reach", which was never established. This is wrong (finding F1).
  - If `sandbox` permits, the call passes. Acceptable.
- **`refuseCaller`, a run session of hub `own` with role orch and a beam slug** (a beam orch of the owning hub) making a hub-wide pause of the sandbox hub:
  - `callerOf` reads it as a beam caller and the own-reach rule refuses it.
  - `Permits` counts it as a run session, since its slug is not empty, so it is permitted.
  - In the engine, `orchCase` calls `isOrchStrand(deps.Caller)`, which is true for any orch-role name whatever its hub. The result is `OrchRanPause`, so the sandbox hub's own orch is taken as the pauser and is not delegated to or interrupted. This is wrong (finding F2).
- **`refuseOutsideOwnReach`:** a straight move of the old body; the agent, beam and default branches are unchanged. Correct.
- **`refuseCallerIn`:** reads `strandName` once and passes it to both `callerOf` and the `sandbox` closure. The closure runs only when the own-reach rule refuses, so a call on the caller's own pair never reads the machine record. All three call sites (`cli.go:235`, `342`, `417`) still go through it. Correct.
- **Effects in `tenderengine.Pause` for a sandbox agent (not an orch):**
  - The entry's `Caller` is the foreign strand name, which is fine.
  - The "caller's own session" skip (`pause.go:234`) matches nothing in the target hub, which is correct.
  - `orchCase` falls through to the hub's own orch delegation, which is correct.

**Findings**

1. **F1. Severity LOW, class design**
   - Location: `internal/tendercli/cli.go:74-81` (`refuseCaller`).
   - Summary: an operational `underBeam` read error from `refuseOutsideOwnReach` is treated as a reach refusal. When the sandbox check then fails, the read error is dropped and the message claims "the call is outside the caller's own reach", which was never established. The cause the caller sees is the wrong one.
   - Evidence: `cli.go:100-102` returns the read error as the function's error, and `cli.go:78-81` replaces it with the sandbox error.
2. **F2. Severity LOW, class design**
   - Location: `internal/tendercli/cli.go:78-83` (the sandbox pass), reaching `internal/tenderengine/pause.go:510`.
   - Summary: the new permit lets an orch-role run session of the owning hub (a beam's orch, slug not empty) make a hub-wide pause of the sandbox hub. `isOrchStrand` does not check the hub, so `orchCase` answers `OrchRanPause`, and the sandbox hub's own orch is neither delegated to nor interrupted.
   - Evidence: `tenderengine/report.go:250-253` checks only the role; `pause.go:510-512` acts on that check.

**Tool calls**

1. `grep` of `tendercli/deps.go` `HubDeps` and of `tenderengine` revive files: to see how the caller strand reaches the engine. The manifest did not cover `HubDeps` or the engine.
2. `grep` of `deps.go` lines 35–110 and of the `Caller` fields in `tenderengine`: to trace where `deps.Caller` is read, which no manifest file holds.
3. `sed` of `tenderengine/pause.go` (caller default, own-session skip, `orchCase`) and `grep` for `isOrchStrand`: to run the foreign-strand case through the engine.

I created no throwaway repositories.
