# Card 28 — burlerengine-conclusion-rule

**Create:**
- `internal/burlerengine/conclude.go`
- `internal/burlerengine/conclude_test.go`
- `plan:internal/burlerengine#conclusionFacts` -> `type conclusionFacts struct`
- `plan:internal/burlerengine#conclusion` -> `type conclusion struct`
- `plan:internal/burlerengine#conclusionRead` -> `type conclusionRead int`
- `plan:internal/burlerengine#concludeHalf` -> `func concludeHalf(f conclusionFacts) conclusion`
- `plan:internal/burlerengine#TestConcludeHalf` -> `func TestConcludeHalf(t *testing.T)`

**Edit:**
- `internal/burlerengine#Engine.concludeReview`
- `internal/burlerengine#Engine.concludeFix`

**Uses:**
- `internal/burlerengine#auditFixRound`
- `internal/burlerengine/doc.go`

**Intent:** Move the decision `concludeReview` (`review.go`) and `concludeFix` (`fix.go`) make into one pure function over facts, `concludeHalf`, in the new file `conclude.go` (D2).
Behaviour, error texts and the order of the reads stay as they are; each caller's diff only builds the facts, calls the function and acts on its answer.

`conclusionFacts` holds what the caller read and classified:
- `Fix` and `FixFan`, whether the half is the fix half and whether a fix fan is set;
- the run error's classes, which the caller sets with `errors.Is` on the run error as today:
  `SeatNotStopped` (`seatengine.ErrSeatNotStopped`), `NotStarted` (`shuttleengine.ErrNotStarted` without `shuttleengine.ErrSetupScreen`), `RequirementsUnmet` (`shuttleengine.ErrRequirementsUnmet`), and `RunErr`, the error itself;
- `Done`, whether the chair's outcome is done;
- the gate: `GateFailed`, `GateReason` and `GateFindings`;
- for a fix fan, the chair's fork audit and the lens count.
`conclusion` holds what the caller acts on: which result shape to return (the shared part with the error, a not-started result, an empty result, or the full result), the error to return,
whether the fix audit ran with its warnings and fork count, and the ordered reads still due as `conclusionRead` values, of `keepAssistReports`, `acceptReview` and `acceptedReview`.

`concludeHalf` decides in today's precedence:
1. The run error. Seat not stopped outranks not started, and returns the half's shared result with an error wrapping `ErrHalfNotStopped` around the run error.
   Not started without a setup screen is a not-started result with a nil error.
   Requirements unmet counts only under a fix fan, and returns an empty result with the twill engine refusal, which the caller words with `twillEngineRefusal` from its `RunOpts`.
   Any other run error returns an empty result and an error that wraps it as `burler: shuttle run: %w`.
2. For a review, once the run-error branch passes, `keepAssistReports` is due first, whatever the outcome (`review.go:291-295`).
3. The outcome: a half not done returns its result with a nil error.
4. For a done fixer under a fix fan, the fork audit, which the function computes with `auditFixRound` from the facts' audit and lens count, an I/O-free function of `cluster.go`.
   A violation outranks a failed gate and is returned as the error.
   The audit counts as ran whenever it is computed, a violation and a nil audit included, so the conclusion carries its warnings and fork count then too.
   The caller logs the audit's warnings and sets `Forks` and `Warnings` only when the conclusion says the audit ran, before it returns a violation, as `fix.go:369-381` does today.
5. The gate: a failed review gate is the error `burler: the reviewer reached done but its review gate failed, so the round has no verdict: %s`, naming its reason, or its findings when it carries no reason;
   a failed fix gate returns the gate with a nil error.
6. Otherwise the acceptance read is due: `acceptReview` for a review after `keepAssistReports`, `acceptedReview` for a fix.
The callers run the due reads in the conclusion's order, so a review's `keepAssistReports` then return, and `keepAssistReports` then `acceptReview`, are both expressible.
The doc comments of `concludeReview` and `concludeFix` say they read, classify and act, and point at `concludeHalf` for the precedence; `doc.go` names neither and stays as it is.

`TestConcludeHalf` is one `tier0` table test in the new file `conclude_test.go`, in package `burlerengine`.
It opens with `tiergate.Require(t, 0)`, and its rows build `conclusionFacts` by hand, call no exec and no shuttle, and assert the conclusion from literals.
It holds a row for each branch of the precedence that broke before or guards a run's state:
seat not stopped together with not started; not started without a setup screen;
requirements unmet under a fix fan, and the single fixer's requirements unmet, which keeps the generic wrap with no fan key (the case `fix_test.go:315` pins);
another run error; a review not done, with `keepAssistReports` still due; a review gate failing with a reason and with findings alone; a passing review, with `keepAssistReports` then `acceptReview` due;
a fix not done; a fork violation with a failed gate, which the violation outranks, the audit marked ran with its fork count; a fork count warning with a passing gate, the audit marked ran;
a nil fork audit under a fix fan, the audit marked ran with its zero-forks warning; a failed fix gate; and a passing fix, with `acceptedReview` due.
A setup screen gets no row: the caller's `errors.Is` leaves `NotStarted` unset for it, so its facts equal another run error's; card 29's flow reaches that classification.
`review.go`, `fix.go` and `cluster.go` are not ratchet-listed in `cmd/lym/filelength_test.go`, so no ratchet entry changes.
Estimate: under 0.1 seconds added to one `tier0` run.

**ImpactSummary:** Two unexported burlerengine methods delegate their decision to one new pure function in a new file; the exported Review, Fix and Resume surface and every other package are unchanged.
