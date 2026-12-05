```yaml
lens: code-scope
outcome: reported
```

Task: map each change in the diff to the decision that asks for it (code-scope lens), and flag any change no decision asks for and any decision no change builds.

**Decisions.** The answer key is the decision record alone. The board entry's Goal takes D6 only.

- G1: at full, a writer row blocked with class unnamed goes to the tackler as today.
- G2: a tackler's hand-back goes to the arbiter before the orch.
- G3: the arbiter takes the tackler's recommended option or its own when the call stays within the entry's goal and record. It records the call with `lym loom decision add --by arbiter` and resumes the run.
- G4: the arbiter hands on to the orch for D3's hand-on cases, or for a call that needs the view across runs.
- G5: the tackler's hand-back names one recommended option first.
- G6: each call records a hub event with its actor and class `lym-settle`.
- G7: no fresh writer retry is added.
- Exports: the arbiter case for a tackler's hand-back in `shedarbiter`, and `arbiterstop`'s eligibility for it.
- Added after Discussion entries:
  - "D6: tackler, then arbiter, then orch" restates G1–G7.
  - "D5 and D6 stand…" keeps D6 as written and keeps G5 and G7.
  - "D3 stands; every call names that agent" is G6.
  - The entries on the parent's directions, D9's triage agent, the note flag, D1's piecer, D4, knock-off, D5, D7 and D8 belong to other parts of the Sketch. This entry's Goal takes D6 alone and none of them, so they are not scope here.

**Changes and the decision each traces to.**

| Change | Traces to |
|---|---|
| C1: `stopclass` row `ActionTacklerHandBack`, its row in `TestDecide_ActionRows`, and its row in the `docs/overview.md` autonomy table (`internal/stopclass/actions.go:89,143,292`, `docs/overview.md:2227`) | G2. The PATTERN-autonomy-table rule forces the row, and its overview rendering follows. |
| C2: the driver routes the tackler's own hand-back to the arbiter (`internal/sheddriver/drive.go:714`, `arbitrate.go:90-96`, `arbitrate.go:150-152`) | G2. `envelope.Cause == ""` keeps a hand-back the tackler call made itself on the parent's path, which is G2's "tackler hand-back" read narrowly. |
| C3: `ArbiterRequest` and the new `Judge` signature, with its callers in `internal/battencli/drive.go:409,421`, `shedarbiter/seam.go`, and the tests in `call_test.go`, `drive_test.go` and `stopidentity_test.go` | Forced by C2 and the Exports point. |
| C4: `withTacklerQuestion` appends the tackler's question after a hand-on or refusal (`arbitrate.go:111-123,174,213`) | G4. The orch keeps the tackler's options and recommended option on a hand-on. |
| C5: settle outcome "arbiter resume of the tackler's hand-back" (`arbitrate.go:198-201`) | G6. `SettlementEventDraft` already turns an arbiter restep into actor `arbiter`, class `lym-settle`. |
| C6: `arbiterstop` `Stop.TacklerHandBack`, the `Eligibility` gate, the `CheckStop` flag, `doc.go`, and `TestCheckStop_TacklerHandBack` | The Exports point (`arbiterstop`'s eligibility). |
| C7: `shedarbiter` `Input.HandBackPath`, the prompt marker `tackler_hand_back`, `doc.go`, and `prompt_test` | G3 and the Exports point (the arbiter case in `shedarbiter`). |
| C8: `loomArbiterSeam` sets `TakesHandBack` (`internal/loomcli/drivewiring.go:159`); batten's seam does not | G2 for loom runs. Batten runs have no decision record to rule within (G3's bound). |
| C9: tackler stencil asks for the recommended option first, with why (`shed-template-tackler.md:84,92`) | G5, and the record's acceptance criterion. |
| C10: arbiter stencil section `## A tackler's hand-back` and the marker lines (`loom-template-arbiter.md:12-13,58,150-168`) | G3 (take the option, `decision add --by arbiter`, resume with a goto) and G4 (hand on for a scope change, an action no run agent can take, or a call needing the view across runs). Its extra hand-on lines, an unreadable input or a refused verb, cover the closed-scope refusal of the decision verb, which G3's record step forces. |
| C11: `drive.go` arbiter side moved to `arbitrate.go`, with the ratchet entry lowered from 1374 to 1214 (`cmd/lym/filelength_test.go:56`) | Forced by C2. `drive.go` is listed on the ratchet and may not grow, per PATTERN-file-length. |
| C12: `sheddriver/doc.go:155-158` paragraph | Forced by C2 and C4. |

**Each decision and the changes that build it.**

- G1: no change is needed; the existing tackler route stays as it is, and the diff leaves it unchanged.
- G2: C1, C2, C3, C8.
- G3: C7, C10, plus C2's resume path.
- G4: C4, C10.
- G5: C9.
- G6: C5. The arbiter's own `decision add` already records actor `arbiter` and class `lym-settle` through `SettleEventDraft` (`internal/loomengine/arbiter.go:57-61`).
- G7: nothing is added; no change adds a retry, which is what G7 asks.
- Exports: C6, C7.

**Findings:** none. Every change traces to a decision or is forced by one that does, and every decision of this entry is built. No `Pattern-Departure:` trailer is present, and none is needed.

Tool calls: none. Throwaway repositories created: none.
