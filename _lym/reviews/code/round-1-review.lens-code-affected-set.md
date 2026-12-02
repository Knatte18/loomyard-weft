```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what reads, calls or describes it, and checked whether the diff leaves any of those wrong.

**Per change, the set found and whether it is covered:**

- **New field `shuttleengine.Result.DeathCause`, set in `finalize`.**
  - `run.go` field doc and the `doc.go` lines: covered.
  - Readers are `diedError` in `shedadapters` (covered) and the `run finished` log line (covered).
  - Tests at `wait_test.go:276/281` match fields as substrings and still hold.
  - `lym shuttle run` output (`shuttlecli/run.go:186-195`) never emits `deathCause`: see F1.
- **`Result.APIError` now also set on a died run.**
  - `weaverengine/strand.go:225`, `sheddriver/tackler.go:332` and `shedarbiter/call.go:380` read it only inside an `OutcomeAPIError` branch, so they are covered.
  - `shuttlecli/run.go:193-195` emits it whenever it is non-empty, so a died run now prints `apiError`. Neither the help text (`run.go:87-88`) nor `docs/overview.md:714-717` says so: see F1.
- **New sentinel `ErrAgentDiedOnAPIError`.**
  - Its only wrapper is `diedError` in `shedadapters/multillm.go`, and its only reader is `shedtransient.Class`. Both are covered, and `shedtransient/doc.go` is updated.
  - `bouncer.go:1061` (the judge) still wraps bare `ErrAgentDied`. The change description says so on purpose, and the judge is not a seat.
- **New class `TransientAgentAPIError` (`agent-api-error`).**
  - `DriverBounded` leaves it out, so `LeavesToDriver` in `loomcli/looparm.go:69` returns false and the step loop re-steps it once. That matches the commit and summary claims.
  - `sheddriver/driverules.go` `lymClassOf` and `networkFailure` give it no class, so a Go-driven second failure goes to the tackler. That matches the "no bounded row" row at `driverules_test.go:102`.
  - The lists of driver-bounded exceptions in `loomcli/doc.go:20`, `loomengine/anomaly.go:36` and `contracts/stencils/friction/friction-template-reflection.md:52` stay correct, because the new class is not bounded.
  - `pattern/PATTERN-shed-driver.md:159` requires marks to be translated by `shedtransient` at a producer boundary, and the diff complies.
  - `docs/research/loom/lym-state-map-2026-11-15.md:351` is a dated research snapshot, so it is exempt.
  - No closed-set test enumerates the classes.
- **`shedtransient.Class` order.** `doc.go` and the `Class` doc comment are both updated: covered.
- **Producer error text from `diedError`.**
  - The `shedadapters/doc.go` and `multillm.go` doc comments are updated.
  - The existing rows of `TestMultiLLMProducer_*` match on substrings, and the text of a death with no API-error cause is unchanged.
  - The new text adds ` (shuttle: …)` after the `ErrAgentDied` text. No reader parses past that point; classification goes through `errors.Is`.
- **PATTERN.md and commits.**
  - No declared PATTERN changes, and no `Pattern-Departure:` or `Loosened-Check:` trailers.
  - The `Root-Cause:` trailer on 140700150 names the dropped cause and the uniform wrap, which is the defect the diff removes.

**Findings**

- **F1.** LOW, consistency, `internal/shuttlecli/run.go:193`.
  - `lym shuttle run` now prints `apiError` on a `died` outcome but no `deathCause`. A caller cannot tell from the output that the text names the stall the session died in, and the help text at `run.go:87-88` and `docs/overview.md:714-717` describe `apiError` only for an `api-error` outcome.
  - Fix: emit `deathCause` beside `apiError` when it is set, and widen the help sentence. Otherwise, emit `apiError` only when the outcome is `api-error`.
  - Evidence: `internal/shuttlecli/run.go:186-195` and `:87-88`, `internal/shuttleengine/wait.go:2094-2097`.

No other findings.

Tool calls:
1. Searched the repo and the `_bolt` specs for transient-class enumerations, docs of the `apiError` key, and tests on the `run finished` line, because the manifest covered only part of them.
2. Searched `driverules_test`, `shedengine` and `loomcli` tests for closed-set or `DriverBounded` enumerations, and specs and docs for class names. The manifest had not read the tests.
3. Read `docs/overview.md:705-725` and searched `shuttlecli` for `apiError`, to see how the output key is documented.
4. Read the help text at `shuttlecli/run.go:78-100`, to see what it promises about `apiError`.

I created no throwaway repositories.
