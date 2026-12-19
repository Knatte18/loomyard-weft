---
verdict: BLOCKING
findings:
  - id: F10
    carries: F10
    severity: BLOCKING
    class: decision
    location: _lym/plan/03-operator-refusals.md:56
    summary: "Card 3 does not carry the entry that settles this: its rows ARequiredLayerMissingStartsNoSession and ALayerMissingSinceTheApprovalStartsNoSession still hand-write tenter's refusal lines and assert the way-forward texts, where the entry asks for an opaque check error and only no session and the error passed on."
    fix: "No choice is left open: apply the record's entry 'Card 3's missing-layer rows inject an opaque error, not tenter's text'. In card 3's Tests section, replace both rows' text. Each row takes checkErr errors.Join(tenting.ErrRefused, opaque), where opaque is an error holding no tenter wording, such as errors.New(\"opaque check failure\"); neither row reuses the table's refusal variable, which holds a tenter line. Each wants wantErr = opaque itself, so the error is shown to pass on, and wantErrText holding that error's own text, since the table reads an empty wantErrText as a start that succeeds. Each also sets wantRefusal shedengine.RefusalOperatorApproval: the table compares the kind for every refused row and refusedStart marks every tenter refusal, so a row without it fails. Drop the texts 'restore namespaces on this machine', 'shuttle.tenting' and 'tenter approve', and the sentence that says the row fails when the way forward names no layer."
prior:
  - id: F10
    status: open
    answer: "The added entry 'Card 3's missing-layer rows inject an opaque error, not tenter's text' settles the parent's choice, but card 3 is unchanged and still carries the text the entry rules out."
---

# Plan review, round 3

F10's question is answered by the record and its plan edit is not made.
The changes file is empty.
A listed constraint is also broken on an unchanged card, and it is not in `findings`:
see [Unraised constraint violation](#unraised-constraint-violation).

F10 keeps class `decision` only because a carried held finding keeps its class.
What remains is a plan edit, which the parent can rule in scope.

### [BLOCKING] Card 3 still hand-writes tenter's refusal lines

**Location:** `_lym/plan/03-operator-refusals.md:56`

**Issue:** Lines 56-62 inject hand-written `tenter:` lines and assert lym's way-forward wording.
The decision record's later entry requires an opaque error that copies no tenter wording,
and assertions only that no session starts and the error passes on.
The plan therefore contradicts its answer key, and the lines also break `PATTERN-test-stand-ins`.

## Unraised constraint violation

The constraint clause makes every violation of a listed entry a BLOCKING finding and lets a constraint win over the rest of the prompt.
This round's incremental rule admits a new finding only on a changed hunk,
and the round check refused this one as a finding.
The parent has to have it applied, since no fixer takes it from here.

- **Card 4 writes another module's config by hand** (`_lym/plan/04-tent-settings.md:78`, would be BLOCKING).
  `pattern/PATTERN-test-stand-ins.md` says a config file of another module is written by `configengine.Set` over that module's template.
  Card 4's `gate` column writes `internal/gateslot`'s config from a test of `internal/tenting`,
  and its `TestCodeRunConfinement` bullet names no writer for the same file.
  The edit: create `<bolt>/_lym`, which `configengine.Set` requires, then call
  `configengine.Set(configengine.Dirs{Board: bolt}, gateslot.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: gateslot.ScoperKey, Value: tt.gate}})`.
  The `TestCodeRunConfinement` bullet names the same call with the value `go`.

## Focus verdicts

- **Source of the injected errors (card 3):** the card's own literals, with no recording.
  `PATTERN-test-stand-ins` is not met, and the record accepts no such text: it rules it out.
  This is F10.
- **Would each assertion fail without the way forward:** `restore namespaces on this machine` and `shuttle.tenting` would.
  `tenter approve` would not, since the injected line ends in `run tenter approve`.
  F10's fix removes all three assertions, so no separate finding is raised.
- **The `gate` column (card 4):** written by hand, against the entry.
  See [Unraised constraint violation](#unraised-constraint-violation).
- **`tentSettings` and gate config errors:** every `gateslot.LoadConfig` error but `ErrConfigAbsent` refuses a tented start.
  That covers a stack that does not merge, an invalid value in any gate key, a scoper naming no row,
  a retired key and a hub a newer build reconciled.
  `gateslot.LoadLaunchGuards` still reads the language row from the merged stack after a failed full load.
  The card states that refusing is intended, and the decision record does not ask for it.
  Its reason, that the settings would otherwise be lost, does not hold where the row is readable.
  This would be MEDIUM, on an unchanged passage.

## Effect of the entry on coverage

Once F10 is applied, no planned test reaches `tenting.RequiredLayerMissing` or the two new branches of `refusedStart`.
The entry accepts this, so no finding asks for a test.
The planned `requiredLayerLine` does match the format tenter v0.16.0 writes at `cli/command.go:573-574`.
The two rows then behave as `ARefusedStartStartsNoSession` does; they are kept because the entry names them.

## Below the incremental bar

These are not findings: each sits on an unchanged passage and breaks no listed entry.

- Card 2, `TestTentAccount`'s session rows need the home of the fixture `startTentSession` builds, for `agentCacheOf`.
  `startTentSession` returns no home, and card 2 does not list it.
- Card 2, `ensureBeneath`: `os.Mkdir` after `os.Lstat` fails when a concurrent start creates the directory between the two.
