## Goal

```markdown
## Goal

Try the rewrite of docstrings and comments on one package, `internal/termwindow`, to the writing rules of this repository's skills.
You are the coordinator: the operator works with you in this pane.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your whole instruction for the rewrite, but for the scope below, and its first step is the agreement with the operator.

## Scope of this trial

- Take `internal/termwindow` alone, in the rounds `short` and `long`: no `doc` round and no lead.
- Run each round as that text's pilot does: divide it with `--include internal/termwindow`, run its blocks yourself,
  show the operator the diff, and set right what they dislike until they approve the round.
- End by giving the operator the settings they approved, for the later rewrite of the whole repository:
  the focus, the model and effort of each round, and the `--rate`.

The rewrite of the whole repository is a later task, which runs with no other run in flight.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-23): Second short pilot on an unseen package

Decision: The short round is piloted again on internal/termwindow with a sharper focus text for Haiku, and then on internal/friction, a package the focus text was not written from.

Rationale: Haiku's first run left errors, and Sonnet over the whole repository costs too much; a result on termwindow alone would not show that the text holds elsewhere.

### Added after Discussion (operator, 2026-12-23): The pilot ends early, and a follow-up does the rest

Decision: This task ends without the long round, without approved settings and with no change to any repository file. A follow-up task, started after rewrite-worker-points has landed, pilots short again with the new prompt, pilots long, and gives the operator the settings.

Rationale: The pilot showed that the worker prompt has to be sharpened for Haiku first, and that change is made in rewrite-worker-points. The trial's rewritten files were not approved, so they are restored.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
