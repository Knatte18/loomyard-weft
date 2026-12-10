## Goal

```markdown
## Aim

Cut `internal/loomcli`'s tier1 time by the measured waits and repeated setups,
ranks 2 and 5 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` (section "internal/loomcli", Redesign steps 1, 3 and 4).

## The change

- A fixture that runs `lym` verbs ends the hub's `lym loom pusher` before it waits for the rest,
  so no test waits out the 10 s patience for a pusher a verb left running.
- `TestParentPush_PlainRunsOnThePrime` and its kin become one flow over a template of three or four pairs,
  the decision rows left to `internal/runpusher`'s tests.
- The single-seam tests share hubs: the seven that copy a hub for one seam check,
  the three that repeat one merge setup, and the approve and seed rows with their hub copies, become steps over a few hubs.
- Leave the queue and landing flows as they are: a later task redesigns them.

## Measure

Before and after: two tier1 calls a side, the package alone, the hub's gate status read before each call, figures in the change description.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - measurement-shows-no-tier1-cut (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-713d11 -->
- Ruled by arbiter on 2026-12-10, on finding F3, at round 1 at Code-Bouncer of run ts-loomcli-pusher: Keep the before figures at c771b88ee as taken. A rise in the package total while another worktree's tier2 run shares the machine does not count against the aim; the per-test drops (TestHubEvents_WritingVerbsRecordOneEventEach and the parent push tests summed) are the evidence of the cut. The fixer takes the after figures again at the branch's final commit: two calls of lym gate test --tier 1 ./internal/loomcli, the package alone, with the gate status read before each, recording which other runs held a slot. A quiet gate is not required. In _lym/landing/summary.md's Measurements section, the fixer replaces "run alone on this machine" with wording that says the package ran alone while another worktree's tier2 run shared the machine, and drops the line saying the after figures predate the restored steps.
<!-- /lym:ruling arbiter-r1-713d11 -->
