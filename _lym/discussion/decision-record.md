## Goal

```markdown
Operator decision (2026-12-26): a farm that is down must not stop the gates.
The farm may go down at any time, and the gate then runs on this machine instead.
A short wait first is fine, in case the loss is only a hiccup in the network.

## Now

A `--gate finalize` call with no `--host` never falls back to this machine while `beam.gate_host` is anything but `local`:
`finalizeOnFarm` in `internal/gatecli/farmchoice.go` pins it to the farm.
On 2026-12-26 at 12:02 UTC the operator closed the farm window on Septim.
The landing gate of `fixture-kill-wait-flake` then got a farm fault, kept the lock on `main` and tried again with pauses,
so nothing could land until the farm was back.
Every other gate call already does what the operator asks for under `beam.gate_host: farm-first`:
it waits up to `farmcore.FarmFirstWait`, two minutes, for a peer expected back, and then runs here.
This hub is set to `farm-first` from 2026-12-26.

## The work

- Under `beam.gate_host` `farm-first` or `auto`, a finalize call with no `--host` prefers the farm,
  waits for a peer at most `farmcore.FarmFirstWait` in all, and then runs on this machine's slots.
- The same holds when the farm is lost in the middle of a run: the run gets a peer within that bound, or is rerun here.
- Under `beam.gate_host: farm`, and with `--host farm`, a call still waits on peers alone and never runs here.
- A language this machine is kept off still never runs here.
- The output says in one line that the farm was gone, how long the call waited, and that the run goes here.
- The landing keeps its lock and its own retry only for a fault this fallback does not settle.
- Update the texts that state the old rule, among them `internal/gatecli/farmdoc.go`, `internal/gatecli/cli.go`,
  `internal/gatecli/budgetdoc.go`, `internal/beamsetting/beamsetting.go`, the `gate_host` line of
  `internal/dobbyengine/template.yaml` and `docs/gate-farm.md`.

Read first why `2952f3fa8` and `6f9bb4e7f` pinned the landing gate to the farm, and keep what still holds:
a farm fault is no verdict on the code, and blames no run of a landing batch.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-lost-mid-run-no-peer-untested (class scope, severity MEDIUM, open in rounds 1)
  - peer-rerun-unmovable-skips-fail-as-code (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
