## Goal

````markdown
Imported from [issue #392](https://github.com/Knatte18/loomyard/issues/392).

## What happened

A code review finding, backed by a decision entry of the run, asked for a whole tier2 run on the farm as proof.
The fixer tried `lym gate test --host farm --tier 2 --all`, and it was refused before it started, because a run agent's call of the tmux tier must name a package.
The refusal reads:

```
gate test: a run agent's call of tier2, the tmux tier, names no package, so it would start every tmux test of its scope; way forward: run one test with lym gate test --tier 2 <the package that holds the test> -- <a filter selecting one test>
```

The fixer had to defer the finding, to be closed by the parent or the operator running the tier from a session allowed to, or by ruling that other tests count as the proof.

## Why it is abnormal

The run records a requirement that no agent of the run is allowed to meet.
Nothing flags this when the decision is recorded or when the review raises the finding, so it surfaces only when the fixer hits the refusal.
The refusal's way forward (one filtered test) cannot produce the whole-tier proof, and it names no one to hand the whole run to.
The refusal also applies to a call with `--host farm`.

## What to do

Pick one or more:

- Let a run agent run the whole tmux tier on the farm when a recorded decision asks for it, if the memory and stray-process reasons for the refusal do not hold there.
- Have `lym loom decision add` and the review instructions state that a run agent cannot run a whole tmux tier, so no decision or finding asks for it.
- Make the refusal name the way to get a whole-tier run, such as asking the parent.

Provenance: task `farm-dotnet-on-path`, note `burler-code-r1.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - no-whole-tier-route-under-full-autonomy (class consistency, severity MEDIUM, open in rounds 1)
  - rubric-bullet-drops-answer-key-whole-tier-ask (class consistency, severity MEDIUM, open in rounds 1)
  - tmux-tier-refusal-claim-exceeds-enforcement (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
