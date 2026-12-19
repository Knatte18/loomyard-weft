## Goal

```markdown
## Why

The operator wants every gate run that can go to the farm machine to go there: neve runs the agents and is overloaded.
On 2026-12-19, 260 of 1,151 gate runs that were not carried ran on neve, per `placement` in `_bolt/.lym/gate/runs/20261219*.json`.
About 100 of those came from churn, not from a choice:

- 41: the listener was draining because the lym binary was replaced;
- 34: no farm connected; 10: no listener running; 5: the listener had just started or lost its connection;
- 19+: the build ids differed; 8: a deploy was under way;
- 15: the run had no verdict on the farm, so it reran locally.

A further 95 were picked by the chooser, with no cause given: tier0 (74) is weighed as under `auto` and goes to the farm only when it finishes 10% earlier (`farmcore/route.go` `MoveMargin`, `farmchoice.go` sets farm-first only for `run.number > 0`).

## Change

- A listener restart after a binary replace, and a farm redeploy, hand a run over or wait for the new listener and build, within a bounded window, rather than run it locally.
  A build id mismatch during a deploy resolves the same way, once both sides run the new build.
- Under `beam.gate_host: farm-first`, tier0 goes to the farm whenever the farm has a free slot, as tier1 and above do.
- A run stays local only on a stated cause; the chooser's empty-cause local pick is gone under farm-first.

## Done when

- A tier1 test through the farm kit pins that a run started during a listener restart runs on the farm.
- A tier0 table row pins tier0 farm-first with a free slot.
- Every gate passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F6 (class decision, severity MEDIUM, open in rounds 1)
  - F7 (class decision, severity MEDIUM, open in rounds 1)
  - farm-first-wait-bounded-per-call-not-per-run (class design, severity MEDIUM, open in rounds 1)
  - farm-first-waits-on-ssh-start-of-down-peer (class decision, severity MEDIUM, open in rounds 1)
  - farm-wait-lost-behind-draining-listener (class design, severity MEDIUM, open in rounds 1)
  - gate-host-settings-text-stale (class consistency, severity MEDIUM, open in rounds 1)
  - no-verdict-rerun-local-during-redeploy (class decision, severity MEDIUM, open in rounds 1)
  - summary-omits-unrun-tier1-tests (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-056c84 -->
- Ruled by arbiter on 2026-12-19, on finding F6, at round 1 at Code-Bouncer of run farm-keep-runs-on-septim: Keep option (a). A farm-first run waits for a gate call's recent SSH start of the chosen peer's server. The goal's Why counts 'no farm connected' and 'no listener running' runs as churn to remove. The wait is bounded by farmcore.StartRetry, inside the per-run farm-first bound farmcore.FarmFirstWait, and the run then stays local with a stated cause. internal/gatecli/farmdoc.go already says a farm-first call expects a dial from such a start, and the GateHostFarmFirst comment says it waits a bounded time for a farm expected to take runs again. Nothing is left to change.
<!-- /lym:ruling arbiter-r1-056c84 -->

<!-- lym:ruling arbiter-r1-c52402 -->
- Ruled by arbiter on 2026-12-19, on finding F7, at round 1 at Code-Bouncer of run farm-keep-runs-on-septim: Accept the gap and keep the description's statement that the no-verdict rerun is unchanged. A farm server takes a release, whether deployed over SSH or pushed, only once its active runs end: lymnet/farmserve takeInstalled and the updater's await hold new grants and restart only once no run holds slots. A redeploy or a listener drain therefore ends no farm run without a verdict, and the goal's redeploy bullet is met by the wait before placement.
<!-- /lym:ruling arbiter-r1-c52402 -->
