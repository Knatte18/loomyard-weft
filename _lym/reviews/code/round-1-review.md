---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1836
    summary: The prose the diff rewrote states the fresh-grant rule without condition, but a grant carried into a later generation raises the cap only by one, which can leave it at or below the granted round.
    fix: "Name the carried case, or stop claiming the raise passes the granted round, at each site the diff rewrote. In docs/overview.md after line 1837 add the line \"A grant carried into a later generation, whose round numbers start afresh, raises the cap by one.\" In internal/loomcli/circling.go:728 change \"raises to one past the granted round\" to \"raises to one past the granted round in the generation that granted it\". In internal/arbiterstop/budget.go:21 write \"A segment that holds a grant has that cap raised past the granted round in the generation that granted it, and by one in a later one.\" In internal/shedadapters/doc.go:209-210 and the internal/shedadapters/capgrant.go:2-3 header, qualify \"so the round after the granted one runs\" the same way, with \"in the generation that granted it\". In internal/shedadapters/bouncer.go:1358 keep the comment on its one line, since bouncer.go sits on its file-length ratchet, for example \"atHardCap reports whether round is at or past the hard cap as the segment's hard-cap grant raises it.\""
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/capgrant.go#GrantedHardCap
    summary: A carried grant reads as fresh when a later generation writes a byte-identical escalation record at the granted round, so the cap rises to max(hardCap, round) + 1 and buys a second extra round.
    fix: "Record the generation in the grant and compare it. In internal/shedadapters/capgrant.go add `Generation int `yaml:\"generation,omitempty\"`` to HardCapGrant. In RecordHardCapGrant, set it from readGenerationRecord(runDir) (internal/shedadapters/settlerecord.go:174, generationRecord.Number) when found. In GrantedHardCap, treat the grant as carried, returning hardCap + 1, when both the grant's Generation and the run directory's generation record are set and they differ. Keep the digest check for a grant or run directory without a generation, which covers a grant written before this change and a Bouncer told no Subject seam. Unverified: that every generation start writes a generation record with a rising Number; startNextGeneration (internal/shedadapters/amendment.go:31-44) does, and the entryClear path through archiveRunDir in bouncer.go was not traced for it. Add one row to TestRecordHardCapGrant (internal/shedadapters/circling_test.go) that carries the grant into a run directory holding a higher generation record and the same escalation bytes, and asserts GrantedHardCap returns hardCap + 1."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/circling_test.go:78
    summary: "The fake's comment says each grant raises the cap by one more round, and its stub returns hardCap + granted + grants, which models only a grant recorded at the cap; the diff replaced that rule."
    fix: "In internal/loomcli/circling_test.go:77-78, reword the comment on extraRound, granted and grants to say that the fake raises the cap by one for each grant, as a grant recorded at the cap does, and that a grant past the cap is covered in shedadapters. Leave the stub at line 111 as it is. No loomcli row reaches a grant past the cap, and the cap rule lives in GrantedHardCap, which TestBouncer_Escalation_RecordedDecision drives through its new row."
---

The diff makes the change the Goal's first branch asks for.
`circling continue` now honours a grant recorded for the escalated round, and the one extra round runs.

I checked the Root-Cause against the run that showed the bug, peer-service-pairing:

- `_lym/reviews/plan/hard-cap-grant.yaml` names round 4 with digest `7f3ad8f9…`, and `sha256sum` of `round-4-escalation.md` gives the same digest. The grant is fresh under the new rule.
- The record is generation 1.
- Round 3 converged, and round 4 reviewed a later change in the same generation (`round-4-changes.md`). Round numbers did run past the plan cap.
- The Goal quotes the refusal as "hard cap 4". Under the old code that is `hardCap + granted`, so the plan cap was 3, as the trailer says.
- With the new code, `GrantedHardCap(dir, 3)` returns max(3, 4) + 1 = 5, so the continue at round 4 passes the verb and the Bouncer runs round 5.

Lifecycle of the hashed record, which the focus asked me to settle:

- `escalateRecording` writes the record only when none exists.
- `rejudge` archives the verdict, ledger and next focus, never the escalation.
- `retireContinue` runs at round R only when `atHardCap(R)` holds, and a fresh grant makes it false.
- The accept-only retire paths cannot follow a grant: `continue --extra-round` records the continue in the same call, and `ErrCirclingDecided` refuses a second decision.

So the cap stays raised from the grant until round R + 1 has run and been judged.
At R + 1 the cap equals R + 1, so that round is at the cap and no second round follows.
The Bouncer row the diff adds reaches the max branch: round 2 under cap 1, which re-escalated hard-cap before the fix.

Merge danger: the grant's file shape is unchanged and no config meaning moves.
The `two-way` door holds, and so does the `shedadapters` blast radius, since every cap reader goes through `GrantedHardCap` there.

### [MEDIUM] Cap prose omits the carried-grant case

**Location:** docs/overview.md:1836

**Issue:** The overview, the `circling continue` help text, `BudgetRuling.MayContinue`'s doc, the package doc, the `capgrant.go` header and the `atHardCap` doc each state, with no condition, that the grant lifts the cap past the granted round.
The code gives a grant carried into a later generation only `hardCap + 1` (`capgrant.go:89-93`).
Take a grant at round 4 under cap 3 carried into generation 2: the cap there is 4, not 5.
Only `GrantedHardCap`'s own doc states the exception, and the change description names it as a design decision.

### [LOW] A repeated escalation record makes a carried grant read as fresh

**Location:** internal/shedadapters/capgrant.go#GrantedHardCap

**Issue:** An escalation record holds no generation number or timestamp (`escalation.go:78-97`).
A later generation that escalates the granted round with the same cause, marks and detail writes the same bytes.
The digest then matches, and the carried grant earns max(hardCap, R) + 1 instead of hardCap + 1.
That harms only a grant recorded past the cap, the case this diff opens.
Before the diff, the digest decided only the facts' `GrantCarried`; now it also decides the cap.

### [LOW] The loomcli fake's grant comment describes the replaced rule

**Location:** internal/loomcli/circling_test.go:78

**Issue:** The comment says each grant raises the cap by one more round.
The diff changed the stub at line 111, which returns `hardCap + f.granted + f.grants`.
Both match the real rule only for a grant at the cap.
A reader takes the stub for the rule, which it no longer is.

## Rejected

- The continue verb reads the perch's unclamped hard cap, while `Bouncer.atHardCap` clamps it in an amendment generation. That divergence predates the diff, the diff does not widen it, and the Goal does not ask for it.
- No test covers `GrantedHardCap`'s carried branches (absent record, digest mismatch) or its unreadable-record branch. These branches did not break before and guard nothing the test-economy rule counts as critical, so their missing tests raise no finding. F2's fix adds the one row its own change needs.
- The code-scope lens raised no finding. Every change traces to the Goal's first branch or is forced by one that does.
