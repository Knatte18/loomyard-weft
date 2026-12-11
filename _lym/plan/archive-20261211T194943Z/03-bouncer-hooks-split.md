# Card 3 — bouncer-hooks-split

**Edit:**
- `internal/shedadapters#BouncerConfig`
- `internal/shedadapters#Bouncer.blockingEscalates`
- `internal/shedadapters#Bouncer.awaitsOperator`
- `internal/shedadapters#Bouncer.escalateRecording`
- `internal/shedadapters#escalationHeader`
- `internal/shedadapters#escalationState`
- `internal/shedadapters#writeEscalation`
- `internal/shedadapters#EscalationFacts`
- `internal/shedadapters#ReadEscalationFacts`
- `internal/shedadapters/doc.go`
- `internal/shedadapters#TestBouncer_AutoAccept`
- `internal/shedadapters#TestBouncer_HardCapAwaitsOperator`
- `internal/shedadapters#requireEscalationState`
- `internal/shedrecipe#Env`
- `internal/shedrecipe#bouncerEntry`
- `internal/loomcli#loomCLI.wire`
- `internal/loomcli#TestWire_DefaultConfig`
- `internal/testkit/envkit#FullEnv`
- `internal/battencli#intentionallyNil`
- `internal/arbiterstop#ExtraRoundOpen`
- `internal/arbiterstop#TestEscalationEligible`
- `internal/loomcli#TestLoomArbiterSeam_AwaitsOperator`
- `internal/loomcli#TestCirclingVerb_Records`
- `internal/loomcli#TestCirclingVerb_Refusals`
- `internal/shedarbiter#TestCall_SpawnPath`
- `internal/shedarbiter#TestSeam_JudgeRulings`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `plan:internal/stopclass#ActionBlockingEscalate`
- `internal/shedrecipe/doc.go`
- `internal/arbiterstop/doc.go`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`
- `internal/testkit/envkit#TestFullEnv_PathFieldsAbsoluteUnderOneRoot`
- `internal/testkit/envkit#TestSeamMarkers_ReflectiveTestsAreMarked`

**Intent:**
Split the Bouncer's one `FullAutonomy` hook in two, each asking its own row (D2), and let the arbiter's extra round open without the operator-alone mark.

Hooks.
`BouncerConfig.FullAutonomy` and `shedrecipe.Env.FullAutonomy` go.
Each struct gains two fields, both `func() bool`, nil reading false:
`SpentBudgetEscalates` answers whether a spent budget over an open BLOCKING entry, a red gate or an unreadable ledger escalates to the parent,
and `HardCapOperatorAlone` answers whether a round at or past the hard cap that holds what no accept passes is the operator's alone.
`bouncerEntry` copies both from `env`.
`loomCLI.wire` sets them from one level read each through `hubgeom.AutonomyWithRefusal(location, location.WorktreeName)`:
`SpentBudgetEscalates` answers `stopclass.Decide(stopclass.ActionBlockingEscalate, level, read) == stopclass.VerdictLym`,
and `HardCapOperatorAlone` answers `stopclass.Decide(stopclass.ActionAcceptHeld, level, read) == stopclass.VerdictHeld`.
`Bouncer.blockingEscalates` reads `cfg.BlockingEscalates || SpentBudgetEscalates()`, and `Bouncer.awaitsOperator` reads `HardCapOperatorAlone()` where it read `FullAutonomy()`.
While the table still reads `held` for `accept-held` at `full`, both hooks answer as `FullAutonomy` did at every level, so no run changes behavior in this card; card 8 moves the cell.
The wording of `Bouncer.operatorSettles` and `Bouncer.decideVerbs` stays as it is here, since it is still true while the cell reads `held`; card 8 rewords it with the cell.

The hard-cap fact.
`escalationState` gains `atHardCap`, and `escalateRecording` sets it from `b.atHardCap(round)` on every new record, beside the operator-alone mark.
`escalationHeader` gains `AtHardCap bool` with yaml key `at_hard_cap,omitempty`, which `writeEscalation` writes from the state.
`EscalationFacts` gains `AtHardCap bool`; `ReadEscalationFacts` sets it from `at_hard_cap`, or from `awaits_operator` on a record an older build wrote, since that mark was only ever written at the hard cap.
`ExtraRoundOpen` checks `facts.AtHardCap` where it checked `facts.AwaitsOperator`, and its closed text reads that the round is not at or past its perch's hard cap.
So `hard-cap-extend`'s `lym` cell at `full` opens the extra round over a round at the hard cap with an open BLOCKING finding, every input read and no grant, whether or not the operator-alone mark is set (D2).
`AwaitsOperator` keeps its rule: the mark set and the extra round closed.
The doc comments of `ExtraRoundOpen` and of the file `extraround.go` say so.
The doc comments that named `FullAutonomy` in `bouncer.go`, `shedadapters/doc.go` and `shedrecipe/recipe.go` name the two hooks.

Fixtures.
`envkit.FullEnv` sets both hooks to `func() bool { return false }`.
`intentionallyNil` in `internal/battencli` replaces its `FullAutonomy` entry with one entry per hook, each "loom-only seam, batten runs no review segment".
Every test fixture that builds `EscalationFacts` with `AwaitsOperator: true` to stand for a round at the hard cap also sets `AtHardCap: true`: `TestEscalationEligible`, `TestLoomArbiterSeam_AwaitsOperator`, `TestCirclingVerb_Records`, `TestCirclingVerb_Refusals`, `TestCall_SpawnPath` and `TestSeam_JudgeRulings`; search `grep -rn "AwaitsOperator: true" --include=*_test.go internal`.

File length.
For each file `fileLengthRatchet` lists that this card changes, `internal/shedadapters/bouncer.go` and `internal/loomcli/wiring.go`, the card keeps the file at or under its entry by tightening the doc comments it rewrites;
where those do not offset the added fields, it moves the escalation record's types and reader, `escalationHeader`, `EscalationFacts` and `ReadEscalationFacts`, into another file of `internal/shedadapters`.
Where a file ends below its entry, the card lowers the entry in `fileLengthRatchet` to the new count.

Tests (D2 acceptance, the Bouncer's flow tests at tier0, where they are today).
`TestBouncer_AutoAccept`'s `fullAutonomy` field becomes `spentBudgetEscalates` and `hardCapOperatorAlone`, and the row struct gains `wantAtHardCap`, compared beside `wantAwaitsOperator` through `requireEscalationState`.
Its existing rows set both new fields to what `fullAutonomy` answered; the existing hard-cap row "FullAutonomy answering true at the hard cap leaves a round with an open BLOCKING entry to the operator" sets both true and also wants `wantAtHardCap`.
Its row "at full: a spent budget over an open BLOCKING entry escalates" sets `spentBudgetEscalates` true and `hardCapOperatorAlone` false, as `loomCLI.wire` sets them at `full` once card 8 moves the cell, and wants Awaiting with cause budget, not an accept.
A new row "at full: a hard-cap round over an open BLOCKING entry is not the operator's alone" sets the same pair with `hardCap: 2`, and wants Awaiting with `wantAtHardCap` set and `wantAwaitsOperator` unset, and a brief that offers the accept.
`TestBouncer_HardCapAwaitsOperator` sets `HardCapOperatorAlone` and `SpentBudgetEscalates` true where it set `FullAutonomy`; each row's wanted state gains `atHardCap: true`.
`requireEscalationState` compares `atHardCap` too, reading it back through `ReadEscalationFacts`, so the facts reader is pinned with the writer.
`TestEscalationEligible` gains a row with `AtHardCap: true`, `AwaitsOperator: false`, an open BLOCKING finding and level full, and wants the extra round open: the arbiter still opens it for a hard-cap round left to the orch.
`TestWire_DefaultConfig` asserts that both `c.env.SpentBudgetEscalates()` and `c.env.HardCapOperatorAlone()` answer true over its level that does not read, since `blocking-escalate` answers `lym` and `accept-held` answers `held` there; card 8 pins the hooks at a read level.
The widened tier0 tests add under 0.2 seconds to one tier0 run.

**ImpactSummary:** one Bouncer hook becomes two across shedadapters, shedrecipe, the loom wiring and the env fixtures; the escalation record gains `at_hard_cap`, which the arbiter's extra-round rule now reads; no behavior changes until card 8 moves the accept-held cell.
