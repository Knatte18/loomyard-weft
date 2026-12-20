```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 doc-sentence change agrees with its surroundings (fix-code-consistency lens).

Finding sets left unchecked: none. F1 is a single doc site, and the ruling asks for no twin elsewhere.

1. **MEDIUM**, `internal/battenshed/innerrun_haltquiet.go`, `DriverRecords.Session` doc: "so a call longer than shedverbs.DriverBeatStale lets the records go stale until it ends."
   - **Problem:** "the records" reads as both `DriverRecords`, including `Beat`, and the beat does not go stale if the long call is the waiter.
   - **Evidence:** the `Beat` doc in the same struct says an llm driver runs the `--until-stop` waiter from its session, and the waiter rewrites the beat at every wake. `internal/shedverbs/loopwait.go` says "A live waiter rewrites its beat at least once per waitPollCeiling, so its beat never gets this old." `DriverLive` takes either record, so it stays true through such a call.
   - **Scope of the claim:** it holds for the session's run files, which were the "them" of the first commit. Moving the sentence and replacing "them" with "the records" widened it.
   - **Possible wording:** "lets those run files go stale until it ends". The ruling's own text says "the records", so any rewording departs from it only in that noun.

Outside my scope: `_lym/landing/summary.md`, under Design decisions, says "one tool call longer than that" gets probe passes, with the same unstated waiter exception. The fix did not touch it.

Calls made:
- A grep of the sibling docs and `_lym/landing/summary.md` for "tool call" and "until-stop", plus `internal/shedverbs/loopwait.go` lines 30–48. My context lacked the waiter beat's cadence and the sibling wording.
- Lines 36–46 of `_lym/landing/summary.md`. My context had only the grep hits.
