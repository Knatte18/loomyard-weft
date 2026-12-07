## Goal

```markdown
## What was seen (2026-12-07)

On loomyard's own hub every tier1 and tier2 gate call that includes `internal/gatecli` ran twice:
first on the septim farm, then in full on Neve.
The farm run skipped `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` because `uv is not on PATH` there,
and `placeRun` (`internal/gatecli/farmroute.go`) reruns the whole tier locally when a farm run skipped tests for a missing program.
The farm sends `uv` only with a Python hub's toolchain, so a Go hub's tiers never have it.
With several runs in flight this kept Neve at a load of 40 to 76 on 12 cores while septim stood idle.

The operator installed `uv` in septim's `/usr/local/bin` by hand as a stopgap (2026-12-07).
The same happened with `node` right after:
`TestVitestJUnitContract` (internal/gatecli) and `TestNPMLockInstallsOfflineFromTheRunsOwnCache` (internal/farmserve)
skipped on the farm for `node is not on PATH`, and each sent its whole tier back to Neve.

In a second case (issue #420), `lym gate test` on a farm host answered green while `TestArea` was skipped there,
since the host has Landlock ABI 3; only `--host local` showed the test failing.
A gate on a host unable to run a test reported the same green as one that ran it.

## Idea

- The farm sends every program a tier's tests need, `uv` and `node` included, whatever the hub's language,
  so a Go hub's tier finds them on septim without a hand install.
- A farm run that skipped tests for a missing program or a missing host capability, such as a Landlock ABI,
  reruns only those tests locally, never the whole tier, and the gate's answer names the tests it moved.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F12 (class decision, severity MEDIUM, open in rounds 2)
  - F13 (class design, severity BLOCKING, open in rounds 2)
  - F14 (class design, severity BLOCKING, open in rounds 2)
  - hub-farm-toolchains-lack-uv-node (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-1e9e5f -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 1 at Code-Bouncer of run farm-uv-go-tiers: Accept the gap: the documented route, where a hub whose tests run uv or node names python and typescript in gate.farm.toolchains, is this run's deliverable for the entry's first idea; no code or config change is asked of the fixer.
  Follow-up work outside the run, filed as the board note farm-uv-go-tiers-followup-1e9e5f (Set gate.farm.toolchains to send uv and node on the loomyard hub).
<!-- /lym:ruling arbiter-r1-1e9e5f -->

<!-- lym:ruling arbiter-r2-9d1a87 -->
- Ruled by arbiter on 2026-12-07, on finding F12, at round 2 at Code-Bouncer of run farm-uv-go-tiers: Accept the gap, as ruling arbiter-r1-1e9e5f does: the documented gate.farm.toolchains route is this run's deliverable for the entry's first idea. Setting the hub-wide key is already the follow-up board note farm-uv-go-tiers-followup-1e9e5f, and no code or config change is asked of the fixer.
<!-- /lym:ruling arbiter-r2-9d1a87 -->
