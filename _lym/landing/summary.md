# Card gate runs own packages only; guard step and dependents at batch

The per-card gate (`lym gate test --gate card --card <id>`) ran every package that depends on the card's packages,
then a guard step over the repository's `//lym:guard` tests.
The batch gate after the batch's last card runs both again.
`docs/research/webster/gate-time-2026-11-28.md` measured the card gate's listed tier0 run at 44.8 s per run
over 75.5 packages, of which 2.3 are the card's own, against 5.5 s over 3.3 packages before the dependent scope landed.

## What changes

- **`--gate card` runs the cards' packages alone.**
  Every listed tier of the `card` key runs the cards' packages, plus the main packages under `--main-packages`.
  The call prints one stderr line saying so and naming `--gate batch` as the call that runs the dependents
  and the guard step.
- **`--gate card` plans no guard step.**
  `--guards` still forces one, and the vet step over the cards' packages stays.
- A `--card` call under the `batch` key or under no key is unchanged.
- **The card gate's cold fixer re-runs only the checks that failed.**
  `contracts/stencils/gatefix/gatefix-body-card.md` had the fixer re-run the failed check and then the whole card gate call,
  although that call runs again over the fixer's tree once the fixer ends and judges the fix.
  The prompt now gives one re-run per failure kind, keyed by the run label the report prints,
  and tells the fixer never to run the whole call.
  A failed Go test is re-run with each subtest level anchored apart, and a failed C# test has its own filter form.
- `gateslot.CardGateKey` is now the one exported name for the `card` key,
  and `gateslot.BatchGateKey` replaces its duplicate in `priority.go`.
- The Webster implementer stencil moves its guard-test fix rule from the card gate step to the batch gate section,
  where such a failure now surfaces, and the fix lands as a ` (fix)` commit.
  The Weaver batch template says what the batch gate adds over the card gates.
- The plan spec's verify model, the `gatecli` package doc and help text, the `gate.yaml` template comment
  and `PATTERN-test-speed` state the new split.

The plan-level verify keeps running tier1 over everything.

## Design decisions

- **The guard step moves to the batch gate.**
  The research measured the card gate's guard step at 8.1 of 28.7 card gate minutes per implementer row.
  It estimated that narrowing the listed run to the card's own packages adds about 4.4 min of guard tests back,
  since the narrow run covers fewer of them.
  Against that, 11 batches in its six-row sample had a failed card guard step,
  each of which could now cost one more batch gate round.
  The research put such a round at 3.0 min with the batch gate's tier1 over the dependent packages,
  and at about 1.2 min with that tier over the cards' packages alone, which is how the batch gate already runs it.
  On those figures the guard step would cost the card gates about 12.5 min per row,
  and moving it costs about 2.2 min per row of extra batch rounds, so the trade still holds.
  These are estimates from earlier runs: no row has run under the new scope.
- The rule is keyed to the `card` gate key in code, as the batch key's narrowing is,
  rather than to a new `gate.yaml` field, so it takes effect without a hub config write.
- A `--card` call with no key keeps the dependent scope and the guard step,
  so a hand run of `--card` still covers the dependents and the guards.
- The fixer prompt keeps the `gate_call` marker, now naming the call it must not run.

## To check by hand

- A failure that only a dependent package's test or a guard test outside the cards' packages catches
  now surfaces at the batch gate.
  The batch key has no cold fixer, so the implementer fixes it under its self-fix bound.
- No test exercises the fixer prompt's new re-run rules, and the C# re-run was not run against a C# project.
  In `contracts/stencils/gatefix/gatefix-body-card.md`, check these two behaviours:
  - Every failure kind besides a named test, such as a build, vet, package-level or lint failure,
    has its own re-run that runs the failed check.
  - A failed subtest's re-run runs that subtest:
    the fixer splits the reported test name at each `/`, anchors each part in the `-run` pattern,
    and counts the test as checked only when the log shows its `--- PASS:` line.

## Merge danger

**Door:** two-way
**Blast radius:** gate

A mistake here also reaches the Webster and Weaver implementer prompts and the card fixer prompt.
The hub setting `gate.gates.card` changes meaning: under the `card` key,
`scope: card` meant the cards' packages and their dependents with a guard step,
and now means the cards' packages alone with none.
No config value is rewritten, nothing is pushed or deleted, and the previous binary reads the same file the old way.
