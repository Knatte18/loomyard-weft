## Goal

```markdown
A tenter budget alert names the start id, the events file and the hub whose dobby read it, and says the start may be another hub's. It cannot name the program, run or hub of the start itself.

Every hub on the shipped agent policy shares `~/.local/state/tenter/lym-agent-events.jsonl`, so every hub's prime dobby alerts its own orch on every hub's starts.

Tenter v0.17.0 (tag on 364662b) adds `tenter run --label <text>`, written into every event of the start.

## What to do

1. Bump lym's tenter pin from v0.16.0 to v0.17.0, in `go.mod` and every place that names the pinned version.
2. Set the label to `<hub>/<run slug or strand>` at each tented launch, revival and code run.
3. A prime dobby alerts only on its own hub's starts, and the alert names the run or strand from the label.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F8 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f0148e -->
- Ruled by arbiter on 2026-12-20, on finding F5, at round 1 at Code-Bouncer of run tenter-start-label-attribution: Keep the code: a budget event that carries no label is still sent to every hub's prime with the "may be another hub's" wording. Its hub cannot be told, and dropping it would hide a spent budget. Step 3's own-hub filter covers labelled starts only, and every start lym makes now carries a label.
<!-- /lym:ruling arbiter-r1-f0148e -->

<!-- lym:ruling arbiter-r2-8f9672 -->
- Ruled by arbiter on 2026-12-20, on finding F8, at round 2 at Code-Bouncer of run tenter-start-label-attribution: Keep the code and accept the gap: a budget event with no label still goes to every hub's prime with the "may be another hub's" wording. Host git children carry no label but write no budget events, because the host git policy sets network access none and names no proxy or events file. So every start that can write to the shared events file carries a label, and only an older lym's or another caller's events arrive unlabelled.
<!-- /lym:ruling arbiter-r2-8f9672 -->
