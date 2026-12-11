## Goal

```markdown
## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 10 and 11):
the worktree's tracked config layer `_lym/config/<module>.yaml` gets no category check.
An agent can set there what lym runs outside every tent,
and can turn tenting off for its own worktree, which lands with the task.

## What to build

- The worktree layer refuses `CategoryExecutable` and `CategorySourcedFile` keys, as the local layer does,
  both on load and in `lym config --layer worktree --set`.
  This covers `reed.tmux`, `reed.shell`, `reed.tmux_conf` and `reed.buttons`.
- `shuttle.tenting` is settable only in the hub's default layer in Bolt and the template;
  a worktree, machine or local layer that sets it is refused.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - refused-shuttle-config-runs-unconfined (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-eafa86 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run worktree-config-no-exec: Fail closed. Where the shuttle config load error matches configengine.ErrInvalid, gateConfinement in internal/gatecli/tenting.go and operatorLaunchInTenter in internal/claudecli/machine.go refuse the gate call or the operator launch. The refusal carries the load error and its way forward instead of running unconfined. The warn-and-run fallback stays only for the absent-tenter, non-hub and absent-policy cases. One gatecli test row proves the refusal: a hub worktree shuttle.yaml holding \`tenting: false\` over a default layer holding \`tenting: true\`. The study's claim that change 11 is made then stands unchanged.
<!-- /lym:ruling arbiter-r1-eafa86 -->

<!-- lym:ruling parent-f7db6a -->
- Ruled by parent on 2026-12-11, on finding F2: Out of this run: fail-closed on a shuttle config load error is the board note tenting-read-fails-closed, which runs after this task. Narrow the study's claim only if the fixer already touches it; no code change for F2 here.
<!-- /lym:ruling parent-f7db6a -->
