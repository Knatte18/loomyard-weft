```yaml
lens: walkthrough
outcome: reported
```

Task: the walkthrough lens. I ran each Decision's mechanism end to end and checked the end state against the Decision's stated purpose.

**Decisions walked**
- **D1** — case: at `full` with the default keys, a run lands and its landing is batched, then the flush runs. Purpose not fully met: the batched landing's hub event has no stated writer (F3), and a fold's settle event drops out of the flush (F4).
- **D2** — case: `Decide(triage-agent, full)` gives `lym` and `Decide(darn-from-triage, full)` gives `orch`. Purpose met.
- **D3** — case: at `full`, a cause-`decision` escalation below the hard cap with one decision finding the record does not settle. The arbiter files its note, runs `circling continue --in-scope`, then writes `verdict: resume`. Purpose met.
- **D4** — case: at `full`, a review segment reaches its hard cap with one open BLOCKING finding. Purpose not met as written (F1).
- **D5** — case: at `full`, Finalize's gate fails with one package over its time budget, and the driver reads the stop. Purpose not met as written (F2).
- **D6** — case: a writer row blocked with class unnamed, which the tackler hands back. Purpose met.
- **D7** — case: the orch's autonomy text at `full` for a `profile-or-project` move out of a project. Purpose met.
- **D8** — case: `lym report digest` over a span that includes the switch from `halts` to `full`. Purpose not met (F5).
- **D9** — case: the triage cadence fires at `full` with three notes, and the agent makes one darn task, folds one note and leaves one as a note. Purpose met for the outcomes, but F4 drops the fold's report line.

**Findings**

**F1 — MEDIUM, design — D4 (`decision-record.md`, D4): D4 never names who records the `circling continue` after the grant.**
- Today `decideDrive` relays the stop when `AwaitsOperator` holds (`internal/sheddriver/driverules.go:300-301`).
- With the grant, `AwaitsOperator` goes false and the next case sends the stop to the arbiter (`internal/sheddriver/driverules.go:302-303`). The driver has no action of its own that records a circling decision.
- The escalation also stays recorded under cause `hard-cap`. D3 lets the arbiter close only a cause-`decision` escalation, and D4 says nothing about how the arbiter rules a hard-cap escalation with a BLOCKING finding.
- So D4's "the driver … continues the round" has no actor that can do it. The D4 acceptance step "the circling continue at the old cap passes" names no caller either.
- Fix: name the actor and its verb, such as "the arbiter, at a cause-`hard-cap` escalation holding a grant, runs `circling continue`", or give the driver a continue action, and say how the cause is read.

**F2 — MEDIUM, design — D5 (`decision-record.md`, D5): D5 does not say how the typed halt kind reaches the driver.**
- The driver builds its stop from the persisted run state. `HandBack` is computed from `st.Error`, the reason text, through `handsBack(st.CurrentProducer, st.Error)` (`internal/sheddriver/driverules.go:158`, `internal/landingshed/handback.go:13-18`).
- No typed field travels from Finalize's halt to that stop today.
- D5 says landingshed "records" the kind and the driver reads "that kind, never the reason text". It names neither where the kind is persisted nor how it survives a driver restart, which its own once-per-visit bound depends on.
- Fix: name the run-state field, or the run record, that carries the halt kind from Finalize to the driver's stop.

**F3 — LOW, design — D1 (`decision-record.md`, D1, "A batched landing clears `landnotice`'s owed line at once"): no writer is named for a batched landing's hub event.**
- Today the `landing` hub event is recorded only after the notice posts, in the same step that drops the owed line (`internal/dobbyengine/landnotice.go:178-183`).
- When the owed line is cleared without a post, that path records nothing unless D1 says where the event is written. The flush reads the event record, so the landing would never reach the report mail.
- Fix: say that clearing a batched landing records its `landing`-class hub event.

**F4 — MEDIUM, design — D1 with D9 (`decision-record.md`, D1 "looked up on the board by the event's slug", and D9's fold outcome): a fold's report line never reaches the orch.**
- The flush scopes events by looking up the event's slug on the board to find its parent beam.
- A triage fold removes the folded note. Its `lym-settle` event then names a slug the board no longer holds, so the flush cannot place it and the line is dropped.
- Fix: carry the beam on the event itself, or have the flush keep an event whose slug is gone, for example scoped by the actor's worktree.

**F5 — MEDIUM, design — D8 (`decision-record.md`, D8): the digest cannot count wakes against batched lines per class from the data D8 names.**
- D8 counts both from the hub events' `class` field. That field says which class an event is, not whether it woke the orch or was batched. A `landing` event woke the orch at `halts` or with an empty key, and was batched at `full` with the default key.
- The flush's own event records "its line count" only, with no per-class split (D8, "Each flush records one hub event naming its line count").
- The current event shape carries no delivery mark (`internal/hubevents/event.go:93-116`).
- Fix: record on each event whether it woke the orch or was batched, or make the flush event list its batched ids or per-class counts.

**Tool calls**
- Read `internal/dobbyengine/landnotice.go` lines 150–200 and grepped where a stop's `HandBack` is set. My context did not show where the landing event is recorded or how the driver builds a stop's hand-back flag.
- Read `internal/dobbyengine/triage.go` lines 300–375. My context did not show how the triage line posts per level and marks notes seen, which the D9 walk-through needed.

I created no throwaway repository.
