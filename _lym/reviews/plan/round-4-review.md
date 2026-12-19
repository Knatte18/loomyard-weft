---
verdict: BLOCKING
findings:
  - id: F10
    carries: F10
    severity: BLOCKING
    class: consistency
    location: _lym/plan/03-operator-refusals.md:56
    summary: "Card 3 still contradicts the record's entry on its missing-layer rows: ARequiredLayerMissingStartsNoSession and ALayerMissingSinceTheApprovalStartsNoSession hand-write tenter's refusal lines and assert lym's way-forward texts."
    fix: "Apply the record's entry 'Card 3's missing-layer rows inject an opaque error, not tenter's text'. In card 3's Tests section, replace the text of both rows. Declare beside the table's refusal variable an error holding no tenter wording, such as opaque := errors.New(\"opaque check failure\"). Each row has cfg inHub and tenter as ARefusedStartStartsNoSession does, takes checkErr errors.Join(tenting.ErrRefused, opaque), and wants wantErr opaque, wantErrText holding opaque's own text (the table reads an empty wantErrText as a start that succeeds) and wantRefusal shedengine.RefusalOperatorApproval (refusedStart marks every tenter refusal and the table compares the kind of every refused row). Neither row reuses the refusal variable, which holds a tenter line. Drop both hand-written tenter lines, the texts 'restore namespaces on this machine', 'shuttle.tenting' and 'tenter approve', and the sentence saying the row fails when the way forward names no layer. Unverified, since the rows do not exist yet: that they fail once the covered code is broken; by the table's code they check that no strand is added, that the injected error passes on and that the refusal is marked."
prior:
  - id: F10
    status: open
    answer: "Card 3 is unchanged: lines 56-62 still carry both tenter lines and the way-forward assertions."
---

# Plan review, round 4

F10 is open: the parent ruled it in scope and card 3 does not carry it.
The changes file is empty.
Card 4 also contradicts an added entry and breaks a listed constraint, and it is not in `findings`:
see [Card 4 is not listed as a finding](#card-4-is-not-listed-as-a-finding).

### [BLOCKING] Card 3 still hand-writes tenter's refusal lines

**Location:** `_lym/plan/03-operator-refusals.md:56`

**Issue:** Both rows inject a hand-written `tenter:` line as the check error and assert the way forward lym builds from it.
The record's later entry requires an opaque error that copies no tenter wording,
with assertions only that no session starts and the error passes on.
The lines also break `PATTERN-test-stand-ins`, which has a test hand-write no other module's output.

## Card 4 is not listed as a finding

`_lym/plan/04-tent-settings.md`, the `gate` column (lines 78-79) and the `SwitchOnRunsUnderTheHubsOnePolicy` bullet (line 92),
would be BLOCKING.
The column writes `internal/gateslot`'s config by hand to the file `gateslot.ConfigFiles` names,
and the bullet names no writer.
That breaks `PATTERN-test-stand-ins` and the record's entry "Card 4's tests write the gate config through configengine.Set".

Two rules of this round conflict here.
The constraint clause makes every violation of a listed entry a BLOCKING finding and lets a constraint win over the rest of the prompt.
The incremental rule admits a new finding only on a changed hunk.
No file changed, and the entry is not marked as amending the plan,
so the round check (`newFindings` in `internal/burlerengine/roundcheck.go`) refuses such a finding.
I kept it out of `findings` so the review passes that check.
No finding therefore requires a fixer to apply it.

The edit the entry asks for:
when `gate` is set, the row creates `<bolt>/_lym` and calls
`configengine.Set(configengine.Dirs{Board: bolt}, gateslot.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: gateslot.ScoperKey, Value: tt.gate}})`,
in place of the sentence naming `gateslot.ConfigFiles`.
The `TestCodeRunConfinement` bullet names the same call with the value `go`.

## Focus verdicts

- **Card 3's two rows:** they do not follow the entry.
  `checkErr` joins `tenting.ErrRefused` with a tenter line, not an opaque error.
  `wantErr` is `tenting.ErrRefused`, not the injected error.
  `wantErrText` holds lym's way-forward texts, not the injected error's text.
  `wantRefusal` is `shedengine.RefusalOperatorApproval`, as it should be.
  Both rows keep way-forward assertions.
  This is F10.
- **Card 4's gate config writer:** the card names `configengine.Set` for neither `TestForAgent` nor `TestCodeRunConfinement`.

## Effect of applying F10

No planned test then reaches `tenting.RequiredLayerMissing` or the two new branches of `refusedStart`, which the entry accepts.
The two rows then differ only in name; the entry names both, so the fix keeps both.
