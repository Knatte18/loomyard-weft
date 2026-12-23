## Goal

```markdown
## Goal

`lym rewrite divide` sizes its blocks from what earlier workers used, so nobody works out `--rate` by hand.

## What was seen

`DefaultRate` in `internal/rewriteengine/divide.go` is 1.25 context tokens per byte, the same for every round and model.
`lym rewrite check` measures each worker's peak context, but only prints it.
The coordinator spec has the coordinator compare the peaks with the target and set `--rate` itself.

## The change

- `check` stores the measured peak of a finished block with the block's round, model with effort, and file bytes.
  A block with no transcript, whose peak reads zero, stores nothing, and checking a block again replaces its measurement.
- `divide` takes its rate from the stored measurements of the same round and model with effort.
  The rate is the peak less `StartTokens`, per byte of the block's files.
  With several blocks measured, lean to the high side, so that a block does not pass its target.
- A block too small to say much about the cost per byte, since most of its peak is the start cost, does not set the rate.
- With no usable measurement, `divide` uses `DefaultRate`.
- `divide` prints the rate it used and where it came from.
- Judge whether `--rate` still earns its place; keep it only as an override.
- The measurements survive `divide` replacing the round's plan, since the pilot's plan is replaced by the whole round's.
- The coordinator spec drops its step on setting `--rate`, and says that a round's pilot takes at least one block near the full target.

## Check

A table test over the pure rule: no measurement, one, several, a small block, and another model or round.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-23): The leads of a rewrite are part of this task

Decision: On the operator's word of 2026-12-23 this task also makes the leads of lym rewrite ready, in contracts/specs/rewrite-coordinator-spec.md and the shell rule it meets. 1) The spec starts each lead with lym shuttle run as a background command, while edit-directive.md in contracts/stencils/engine/claude and its codex counterpart say 'Never start a background or detached process from the shell'. Settle the two so they agree: the coordinator may start its leads, and knows by which means, such as the background mode of its shell tool; the rule against stray background processes stays for everything else. 2) The agreement with the operator in step 1 of the spec also settles how many leads run at once, with 6 as the default. 3) A lead checks that its skills are loaded before it starts a worker; when one is missing, it starts none, writes which in its report and ends. 4) A round starts with one lead on one area, and the coordinator starts the others once that area's blocks pass their checks.

Rationale: The operator wants it in this task and not in one of its own. Both parts change the same spec, the shell rule can stop the coordinator, and lym shuttle run skips a skill that fails to load with a logged warning alone.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - peak-stored-only-for-passing-block (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-0a0e6d -->
- Ruled by arbiter on 2026-12-23, on finding F1, at round 1 at Code-Bouncer of run rewrite-rate-from-pilot: Accept the code as it stands: "a finished block" reads as one that passes its check, so check stores no peak for a failing block, and a repaired block is measured when it is checked again.
<!-- /lym:ruling arbiter-r1-0a0e6d -->
