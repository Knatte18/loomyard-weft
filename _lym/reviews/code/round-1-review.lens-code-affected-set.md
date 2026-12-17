```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for what the diff's changes force outside the lines it touches.

**List: per change, the affected set**

1. **`newestTurnEnd` gains a third return value (signature).** Its only caller is `readRunActivity`: covered. `gatefixer/strand.go` has a separate function of the same name that already reads API-error turn ends, so it is unaffected.
2. **`AgentActivity.APIError`, its text and `UsageLimit` are now set for a first-turn error.**
   - Readers are `loomcli/looparm.go`, `loomcli/decision.go`, `battencli/wire.go` and `dobbyengine.judgeAgents`. They take the fields as before: covered.
   - Claude's `TurnEndActivity` now gets a `StopFailure` line. It reads only `transcript_path`, which the recorded corpus line carries: covered.
   - The study preamble and index entry are updated: covered.
3. **A run with zero `APIErrorRetries` can now end `OutcomeAPIError` on any lasting API error.**

| Member | State |
| --- | --- |
| `weaverengine/strand.go` `classifyAttempt` | covered, reads lost |
| `shuttlecli/run.go`, `loomcli/brokerrun.go`, `strandbroker/client.go` | covered, pass the outcome and text on |
| `sheddriver/tackler.go`, `shedarbiter/call.go` | covered, and they set retries |
| `seatengine` assistant ending and advisor notice | covered, generic on the outcome |
| `mergeresolve.go`, `landingshed/fixerrun.go`, `landingshed/fixreview.go` | generic non-done path, no wrong answer found |
| `shuttleengine` `attach.go`, `carryover.go`, `waitshadow.go` | covered |
| `shedadapters/multillm.go` `mapOutcome` and `writerExit` | **not covered** (finding 1) |
| `shedadapters/burlerreview.go`, `burlerfix.go`, fresh and resumed paths | **not covered** (finding 1) |
| `websterengine/runlevel.go` | **not covered** (finding 1) |
| `shedadapters/bouncer.go` judge | **not covered** (finding 2) |
| `shedtransient.Class` | **not covered**, never sees this outcome (finding 1) |

4. **The meaning of `APIErrorRetries: 0`.** `Spec`, the package `doc.go` and the `Wait` doc: covered. `docs/overview.md`, `engine.go`, `sheddriver/agentshuttle.go` and the `retryAPIError` doc: **not covered** (findings 3 and 4).
5. **Rules and fixtures.** `PATTERN-shuttle-provider-seam` still describes `retryAPIError` correctly. The `wait.go` ratchet stays at 2153 lines. No stencil describes this behaviour, and no PATTERN change is declared. No existing test asserts the old zero-retries behaviour past ten minutes, as far as my searches showed.

**Findings**

1. **BLOCKING, design. `internal/shuttleengine/apierrorretry.go` `boundAPIErrorStall`; the fix belongs in the callers.**
   - Summary: most row producers read the new `OutcomeAPIError` as an unrecognized outcome, so the stall halts as a plain failure, not the `transient-stop` the entry names.
   - `multillm.go:211-236` handles died and timeout, and the default returns `unrecognized shuttle outcome "api-error"` with no transient sentinel. Its writer seats do the same at `multillm.go:325-326`.
   - `burlerreview.go` and `burlerfix.go` retry a died or timed-out attempt once. Their default branch (`unrecognized burler outcome`) fails at once, and a resumed half errors where a died one respawns.
   - `websterengine/runlevel.go` falls to `master run returned unrecognized shuttle outcome`.
   - `shedtransient.go:56` gives `TransientAgentAPIError` only for `ErrAgentDiedOnAPIError`, which these callers wrap only for a died run (`multillm.go:240-246`).
   - These specs set no retries (`seatengine/prompt.go` `seatSpec`), so before the diff only a rejected model reached these branches.
   - Fix: map `OutcomeAPIError` beside the died-on-API-error case in each producer, wrapping `ErrAgentDiedOnAPIError` or a sibling sentinel with `Result.APIError`, and give burler its retry. Add the case as a row in each producer's existing outcome table test.

2. **MEDIUM, design. `internal/shedadapters/bouncer.go:2368-2379`.**
   - Summary: a judge that ends `api-error` falls to `degrade`, which returns `Stuck`. The died branch just above exists so that a judge that judged nothing spends none of the row's bounce budget.
   - A stalled judge previously reached `degrade` only through its timeout. It now gets there about 20 minutes into a stall.
   - Fix: treat `OutcomeAPIError` like `OutcomeDied` here.

3. **MEDIUM, consistency. `docs/overview.md:896-901`.**
   - Summary: the overview lists every way a run ends `api-error` and says any other turn end never ends a run. The zero-retries re-send and end at the stall bound is missing, so the text is now false.
   - Fix: add the zero-retries rule and its usage-limit exception.

4. **LOW, consistency. Three comments the new behaviour makes stale.**
   - `internal/sheddriver/agentshuttle.go:26-27` says a session idle after an API error would hold the stop silently until its deadline, as the reason judges opt in. The stall is now bounded without opting in; what judges gain is an earlier and repeated re-send.
   - `internal/shuttleengine/engine.go:36` says the outcome comes once "the spec's re-send limit was spent", which does not cover a spec with none.
   - `internal/shuttleengine/apierrorretry.go:77` says a usage-limited session "is re-sent and handed on like any other API error". `boundAPIErrorStall` leaves such a stall standing (`apierrorretry.go:184-186`).

5. **LOW, consistency. `_lym/landing/summary.md`, "Re-send, then end, rather than restart".**
   - Summary: it says ending the run hands the stall to the caller's own handling and names only the weaver. The multi-LLM, burler and webster callers have no handling for it (evidence in finding 1).
   - Fix: correct the claim once finding 1 is settled. The blast radius `shuttle` also names less than the change reaches, since every shed row's halt is affected.

**Tool calls (3)**
- Searched docs, contracts, stencils and Go comments for API-error wording: the manifest held only the overview passage and the shuttle files.
- Read the seat endings, advisor notice, judge degrade path and burler's non-done returns: context had their callers, not these bodies.
- Read tests asserting the outcome, the `wait.go` ratchet entry and Claude's package doc: none were in the manifest.

No throwaway repository was created.
