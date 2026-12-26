```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the board entry's `## Goal`.

**Decisions** (the record has no `Added after Discussion` entries)

- G1: count the push summary's threshold in awake time, so a wake gives the pushers the whole threshold.
- G2: drop the kept held-turn notice when the question itself goes to the orch.
- G3: give the landing gate's "no verdict from the farm" post the same grace after a wake, and check first how the post is timed.
- G4: a question, a halt and a refused push still reach the orch at once.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `dobbyengine/pushsummary.go`: `WokeWithin` condition and its comments | G1. It restarts the threshold at the wake instead of counting awake time (finding 2). |
| `pauserecord/sleep.go` and `doc.go`: `WokeWithin` | Forced by G1 and G3 |
| `dobbyengine/doc.go`: "A machine sleep starts the threshold again" | Forced by G1 |
| `dobbyengine/doc.go`: "The step lands nothing by itself" removed | Forced by G1. The added line would take the file past the 1000-line cap, and it now stands at 1000. |
| `pushsummary_test.go` | Forced by G1 |
| `relayengine/answerer.go`, `wait.go`, `doc.go`, `docs/overview.md`, `answerer_test.go`: `Held` removed from the answerer entry | G2, with its forced docs and test |
| `landingshed/finalize_outage.go`: `WokeRecently` check | G3 |
| `landingshed/finalize_outage.go`: notice moved after the first pause, also with no sleep | Partly G3 (finding 1) |
| `landingshed/deps.go`, `doc.go`, `finalize_batch_test.go` | Forced by G3 |
| `loomcli/landingnotice.go`: `wokeRecently`, its wiring in `landingdeps.go`, `wiring_seams_test.go`, `readsfamily_landing_test.go` | G3 and forced by it |
| `loomcli/landingnotice.go`: `orchNotice` moved out of `landingdeps.go`; ratchet 1022 to 1017 | Forced by G3. `landingdeps.go` may only shrink, so the new wiring needed room. |
| `fabricengine/template.yaml`: key comment | Forced by G1 and G3 |

**Decisions and what builds them**

- G1: the push summary change.
- G2: the relay change.
- G3: the outage and loomcli changes. The timing check shows in the `Root-Cause:` trailer of 461ce41df ("at the first gate call that judged no code").
- G4: no change builds it, and none is needed for questions and halts, whose paths are untouched. The refused push is covered in finding 2.

**Findings**

1. **LOW, scope, `internal/landingshed/finalize_outage.go:46-56`.** The outage notice is delayed by at least the first two-minute pause even when the machine never slept.
   - G3 asks only for a grace after a wake.
   - An outage that ends at the second gate call still sends its notice, but only after the pause. One whose pause or lock recheck ends the landing sends none.
   - The code comment gives a reason: a sleep that broke the call is recorded only at a later dobby tick. That makes this a side effect of building G3, not a separate feature. The summary's design decisions name it, but no entry in the record licenses it.
   - Evidence: `finalize_outage.go:46-56`; `_lym/landing/summary.md`, "also when there was no sleep".

2. **LOW, scope, `internal/dobbyengine/pushsummary.go:154`.** The threshold restarts at each wake, where G1's text says to count it in awake time.
   - A push owed for 29 awake minutes before a sleep waits another 30 after it. Awake time would give 1 more minute. Sleeps closer together than the threshold postpone the summary each time.
   - G1's own purpose clause, "so a wake gives the pushers the whole threshold to catch up", supports the restart, so I would not call it a contradiction.
   - The same condition covers a refused push, which G4 says still reaches the orch at once. It was already held to the threshold before this diff, and my search showed no separate notice for it, so the diff only lengthens that wait after a wake.
   - Evidence: `pushsummary.go:154`; the "Idea" section of the decision record; `dobbyengine/doc.go`, "A failed push sends no mail of its own".

No change is wholly untraced, and no decision is left unbuilt.

**Tool calls**

1. A grep for refused-push handling in `dobbyengine`, `beamcli`, `runpusher`, `loomcli` and `relayengine`: my context did not show whether a refused push has a notice path besides the summary, which G4 depends on.

I created no throwaway repository.
