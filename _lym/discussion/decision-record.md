## Goal

```markdown
## Seen

On 2026-12-16 the triage agent at full made motif tasks of two enhancement notes, `creel-machine-mail-peer-links` and `peer-watch-relea-followup-e1f1b8`, against the operator rule that a motif is for new design only.
The rules for what an entry becomes are written several times in differing words: the Recipes and Profiles sections of `internal/heddleengine/board-policy.md`, `contracts/stencils/beam/beam-template-triage-agent.md`, `contracts/stencils/autonomy/autonomy-kind-triage.md`, `contracts/orchrole/role-triage.md`, and the raddle texts.
Each reader follows its own copy, and run agents such as the triage agent never load board-policy.

## What to build

One rule set in shipped lym, stated once, saying for each entry type what it becomes and with which recipe and profile:

- `bug` (B) and `enhancement` (E): darn, profile `light`, or `solid` where it needs more review. A motif only on an extremely good reason recorded on the entry.
- `feature` (F): motif only when it is new design whose scope needs real planning or whose design needs a Discussion with the operator, else darn; making a task of one stays the `feature-note` row.
- `research` (R): darn, profile `research`, or `driver` for a trial against a real hub.
- `sketch` (S): only a raddle task, by promote.
- `user` (U): never a task.
- Every other type the hub adds: darn unless its description says otherwise.

The set also holds the shared profile choices (`speed`, `light`, `solid`, `wide`, `lean`, `docs`, `research`, `driver`) and the bundling rule (one task for notes touching the same packages).

Every agent and session that makes, promotes, bundles or changes a task reads this one set: the orch, board sessions, the triage agent, raddle, intake, the autonomy module and run agents.
The other texts point at it, or render it in, and never restate it.

The board verbs enforce the parts a program can check: a write that leaves a `bug` or `enhancement` task with recipe `motif` is refused unless it carries a stated reason, which the board stores on the entry and which no run agent may give. A run agent that believes an entry needs a Discussion reports it to the orch with its reason instead.

## Where

Operator decision (2026-12-16): the rule set lives in a short shipped file of its own under `contracts/`, the one source.
No skill is a source: a skill is only a wrapper that loads text into an agent when it needs it.
`board-policy` and `ly:board` only load or point at the file; the rule set never lives inside a skill body.
lym prints the file through a board verb, so run agents and stencils can read or render it.

- The new file under `contracts/` for the set; the Recipes and Profiles sections of `internal/heddleengine/board-policy.md` shrink to a pointer.
- `internal/boardengine` for the refusal and the verb that prints the set.
- The triage, autonomy and raddle stencils and `contracts/orchrole/role-triage.md`, to point at the set or render it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - single-triage-instruction-unrecorded (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ff2a9f -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 1 at Code-Bouncer of run entry-type-rule-set: Keep the single triage instruction (contracts/specs/beam-triage-spec.md), its verb lym beam triage-rules, the PATTERN-stencil-ownership line and the shared job texts rule. The run's parent ordered them during the run, and they serve the goal that the triage texts point at the one rule set and never restate it. No fixer work.
<!-- /lym:ruling arbiter-r1-ff2a9f -->

<!-- lym:ruling arbiter-r2-8a74df -->
- Ruled by arbiter on 2026-12-17, on finding F1, at round 2 at Code-Bouncer of run entry-type-rule-set: The round-1 ruling arbiter-r1-ff2a9f settles this finding. Keep the single triage instruction (contracts/specs/beam-triage-spec.md), its verb lym beam triage-rules, the PATTERN-stencil-ownership line and the shared job texts rule. The code matches the ruling and no fixer work follows.
<!-- /lym:ruling arbiter-r2-8a74df -->
