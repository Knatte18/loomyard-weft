# State once what each board entry type becomes; enforce the motif rule

The rules for what a board entry becomes as a task were restated, in differing words,
in the board policy, the triage prompts and role texts, and the raddle prompt.
Each reader followed its own copy, and the triage agent, which never loads the board policy,
made motif tasks of enhancement notes although a motif is meant for new design.

The rules now live in one shipped spec, `contracts/specs/board-entry-types-spec.md`,
which `lym board entry-types` prints from the hub's copy.
It gives each type's recipe and profile, the profile choices and the bundling rule.
The other texts point at it instead of restating it.

The board also enforces the part a program can check.
A write that leaves a `bug` or `enhancement` task on recipe `motif`, named or by default, is refused
unless the entry carries a non-empty `motif_reason`.

## Design decisions

- `motif_reason` is a new field on the entry.
  A run's agent session cannot set, change or clear it.
  An agent that believes a `bug` or `enhancement` entry needs a Discussion makes no `motif` task,
  and reports that to the orch with its reason.
- The triage agent makes a `motif` task only of a note the rule set gives one,
  no longer of any note that needs a Discussion.
- A task that already stood on recipe `motif` with no reason still takes other writes.
  The check refuses only a write that brings an entry into that state.
- A recurring note files its `motif_reason` with the task, and is refused at filing when it needs one and has none.
- The intake agent cannot put `motif_reason` on a new note.
- The triage agent cannot make an unreasoned motif task of a `bug` or `enhancement` note,
  even when the same write removes that label or folds the note into another.
- How a triage line becomes tasks is likewise one spec, `contracts/specs/beam-triage-spec.md`,
  printed by `lym beam triage-rules` for both the triage agent and the orch.
  `internal/specverb` builds both printing verbs,
  and `PATTERN-stencil-ownership` now says that rules several roles share are one printed spec.
- The triage agent takes each task's profile from the rule set but may still use only `light` or `solid`.
  A note needing another profile stays a note and is escalated to the orch.
- `board entry-types` is allowed in read-only sessions.
  It is refused under `--board-path`, since the spec is read from the hub.

## To check by hand

- The shared triage instruction (`contracts/specs/beam-triage-spec.md`), the verb `lym beam triage-rules`
  (`internal/beamcli/cli.go`) and the shared-job-texts rule in `pattern/PATTERN-stencil-ownership.md`
  go beyond stating the entry-type rules once. Confirm that they belong in this change.
- `internal/boardengine/arrasrelease.go` still offers a plain `"recipe":"motif"` upsert as the way forward
  for an arras task with no stored decision record.
  On a `bug` or `enhancement` task with no `motif_reason`, the new check refuses that write.
- Outside the triage agent, the check reads the labels a write leaves,
  so one write that drops the `bug` or `enhancement` label and sets `motif` passes without a reason.
  A run's agent can make that write on a task it may edit.

## Merge danger

**Door:** one-way
**Blast radius:** board
