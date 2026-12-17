# One entry-type rule set and one triage instruction, read by every role

## Why

A triage agent at full autonomy made motif tasks out of two enhancement notes, against the rule that a motif is for new design only.
The rules for what an entry becomes were written in several places in different words:
the board policy's Recipes and Profiles sections, the triage agent's prompt, the autonomy module's triage mail, the orch's triage role file and the raddle stencil.
Each reader followed its own copy, and the triage agent never loaded the board policy.
The triage rules themselves were also kept in three texts, each in its own words.

## What changes

- **One entry-type rule set.** The new spec `contracts/specs/board-entry-types-spec.md` states once what each type becomes, with which recipe and profile:
  `bug` and `enhancement` become darn with profile `light` or `solid`, and run motif only with a stated reason.
  `feature` runs motif only for new design that needs planning or a Discussion.
  `research` becomes darn with profile `research` or `driver`, `sketch` becomes only its raddle task, `user` is never a task,
  and any other type becomes darn.
  The spec also holds the profiles and the bundling rule.
  `lym board entry-types` prints the hub's copy.
- **The board enforces the motif rule.** Entries gain a `motif_reason` field.
  A write that leaves a `bug` or `enhancement` task on the motif recipe, its own or the board's default, with no `motif_reason` is refused.
  A `motif_reason` set or changed by a run's agent, the triage agent included, is refused too.
  The refusals name their way forward: recipe darn, or a report to the orch with the reason.
  A task that already stood on motif with no reason still takes other writes.
  The field is an upsert key and merges on replay.
- **One triage instruction.** The new spec `contracts/specs/beam-triage-spec.md`, printed by `lym beam triage-rules`, holds every triage rule:
  shared sections for every reader, then one section for the triage agent and one for the orch.
  The triage agent's prompt keeps only its own role: its listing, writes, refusals, escalation and report.
  The autonomy triage mail points at the instruction.
  The orch's triage role file keeps only the `beam.triage_*` settings and points at the instruction.
- **A reusable pattern.** `internal/specverb` builds the read-only verb that prints a deployed spec, and both new verbs use it.
  `PATTERN-stencil-ownership` (in `PATTERN.md` and its background) and heddle's placement rules now say:
  a job's rules that several roles share are one spec, printed by its verb, and each role's text points at it.
- **Pointers in place of copies.** The board policy's Recipes and Profiles sections, its bundling and research-profile lines,
  the raddle stencil's restated darn rule and the `ly:board` skill now point at `lym board entry-types`.

## Design decisions

- Both rule sets are deployed specs, read at call time through `stencilstore`, not embedded text.
  This follows `PATTERN-stencil-ownership`, under which only the orch role is embedded.
  A hub can therefore edit its copy, and the verbs print that copy.
- An operator decision of 2026-12-16 widened the change to a single triage instruction shared by the triage agent and the orch.
  The same decision placed it as a deployed spec with its own verb, and asked for the pattern to be reusable.
  It was given by message and is not written into the change's original statement of work.
- The operator and an orch may state a `motif_reason`; no run's agent may.
- The board refuses only writes that bring a task into the unreasoned motif state, so existing board entries keep working.

## Tests

- `TestMotifReasonGuard` (`internal/boardengine`) covers both refusals and their passing cases:
  operator and orch with a reason, a promote to motif, a cleared reason, a feature task, and a legacy task edited by a run's agent.
  Refused writes leave `board.json` byte-identical.
- `TestTriageStrandGuard` pins that the triage strand's create write of a bug motif task is refused,
  while it may still make a feature note a motif task.
- The specs registry tests pin the two new spec names and where they are deployed.

## Merge danger

**Door:** one-way
**Blast radius:** board
