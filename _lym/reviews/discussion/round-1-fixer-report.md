---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Each candidate now carries a verdict, but the first-seed-only pin rule gets neither verdict the fix offers: it is decided in loomcli by the seedErr == nil guard in seedAndCommitBootstrap (internal/loomcli/sharedbootstrap.go:149-176), over loomshed.Seed's answer, which a leaf loomcore function cannot classify, and a loomcore function over the resulting boolean would decide nothing. The record states that it stays in loomcli, and D4 gives its flow a home (F5). Settled the fix's unverified facts from the code: Ahead-Await rows live in internal/loomshed, local landing in internal/landingshed through loomcore landingreads.go rows, parent-push settle rules in internal/runpusher/parent.go, the autonomy stamp in orchcli.WithRunAutonomy (internal/orchcli/notify.go:91-92), and the pre-bootstrap refusal kind in loomcli's pure stepKindForBootstrapStage (internal/loomcli/step.go:15) with a tier0 table."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report — discussion

## Changes

All edits are in `_lym/discussion/decision-record.md` unless named otherwise.

- F1 (fixed differently): the D2 `internal/loomcli` bullet replaces the deferred judgement with one verdict per candidate, each with its evidence:
  resume refusal (`loomcore.ResumeStepOf`, `NoLiveDriverRefusal`); bootstrap refusal kind (`stepKindForBootstrapStage`, kept in `loomcli` by `PATTERN-leaf-packages`);
  Ahead-Await (`internal/loomshed`); local landing (`internal/landingshed` and `loomcore` `landingreads.go` rows); parent-push settle (`internal/runpusher`);
  notice stamp (`orchcli.WithRunAutonomy`, `loomcore.ParentNoticeLine`); the pin rule stays in `loomcli`.
  The record now says no `loomcli` rule moves. The Bound keeps only the behaviour-change clause.
  Scope In drops `internal/loomcore`, and Scope Out says no rule moves into it.
  The `PATTERN-leaf-packages` constraint and the D2 criterion follow.
- F2: the D2 `internal/burlerengine` bullet names the facts and precedence, the catch-all run error included, and the next-read result.
  D5's third class keeps burler's run-error branches as rows. A new D2 criterion asks for rows per the test-economy rule, with every branch reached.
- F3: D6 prescribes `lym gate test --tier 1 --no-carry`, counts a figure only from a matching `latest.measured`/`latest.host` entry with non-zero `latest.processes`, and pins the tool facts.
  The `Review: D6` criterion and the plan-writer note follow.
  I verified the facts in `lym gate test --help`, `lym gate report --help`, `lym gate report --envelope`, `internal/gatecli/doc.go` and `internal/gatecli/counters.go`.
- F4: the D2 criterion and D4's `planparser` and `burlerengine` bullets now follow the test-economy wording.
- F5: D4's `loomcli` `tier1` bullet turns the `stencilpins` case into a step of the flow that holds the `smoke_prebootstrap` steps, entered through `lym loom step`, which reaches `seedAndCommitBootstrap` (`internal/loomcli/arm.go:720`).
  The fold rule names the exception, and the step's git cost is counted under D4's bound.
- F6: the D2 `internal/planglyph` bullet makes `Delta` and `EncloseAt` callers of one function, with the length match as a fact.
- F7: the D2 criterion now says the git failure stays wrapped, matches with `errors.Is` and `errors.As`, and is outside `ErrQuarryUnavailable`.
- F8: D5 now deletes a `testdata/glyphchain` subdirectory only once no kept test of the package reads it.
- F9: the Constraints table writes `no tier1 test` for `planparser`, `loomrecipe` and `loomengine`.
- `_lym/discussion/support-log.md`: added a Round 1 entry, and noted under Q2 and Q5 what round 1 changed.

No test was added or changed: the target is a decision record, so there was nothing to red-check, and the round had no gate to run.

## Self-check

- fix-consistency, MEDIUM — the D2 Bound still left "no decision" to the plan: fixed; the clause is dropped.
- fix-consistency, LOW — the `PATTERN-leaf-packages` constraint and the support-log ledger Q2 and Q5 still said a rule moves into `loomcore`: fixed.
- fix-consistency, LOW — the support log had no round entry: fixed.
- fix-consistency, LOW — the D4 fold rule contradicted the `stencilpins` home: fixed; the rule names the exception.
- fix-claims — no findings.
- fix-proposal, MEDIUM — burler's precedence left out the catch-all run error: fixed in D2's bullet and criterion.
- fix-proposal, LOW — the burler criterion listed every branch as guarding run state: fixed; the criterion is now conditional and asks only that every branch be reached.
- fix-proposal, LOW — the pins step's git cost was not accounted for: fixed; D4 counts it under its bound and git-call criterion.
  Way-forward's reads confirmed that the step can be reached.
- fix-way-forward, LOW — D5's lower-package list named neither `runpusher` nor `orchcli`: fixed; both are added.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
