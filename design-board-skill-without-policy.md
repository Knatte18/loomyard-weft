# Take the policy and the rare detail out of the ly:board skill

`board-skill-without-policy` · Task · enhancement, board, docs · running · Code-Burler-Review

The operator approved this change in chat on 2026-12-22.

Every orch, triage agent and board session loads two board skills:
`ly:board` (`plugins/ly/skills/board/SKILL.md`), how `lym board` is used,
and `board-policy`, rendered by heddle, which rules to follow and when.
The two stay apart: a hub adds its own rules to the rendered one only, and the intake agent and the default `agent` role load `ly:board` alone.
But `ly:board` breaks `internal/heddleengine/placement-rules.md`, which says no skill body holds a job's rules, and it is far too long for a text loaded in full every time.

## What to do

1. Take the policy out of `ly:board`.
   Policy is who may take a step and when to take it, such as who makes a task, who moves the queue or sets a park,
   when to chain tasks on shared paths, and what an entry's body holds.
   Each such rule moves to the topic spec under `contracts/specs/board-policy-*-spec.md`, or `board-entry-types-spec.md`, that fits it.
   Where a spec, a stencil or the orch role already states the rule, delete it from the skill in place of moving it.
   What the board refuses on its own needs no rule in the skill: the refusal names the way forward.
2. Take the rare detail out of `ly:board`: what each warning says, which cases a flag refuses, and how to repair a half-done rename.
   What the command's own message already says is deleted.
   What a caller has to know before the call goes to `lym board <verb> --help`, unless it stands there already.
3. What remains in `ly:board` is what a session needs in almost every use:
   the kinds, handles and labels in short, one example per common verb, and a pointer to `lym board <verb> --help` and `lym board policy`.
4. Check that each agent which loads `ly:board` without `board-policy` still meets every moved rule it needs,
   through its own stencil or the verb that prints the spec. `internal/agentconfig/template.yaml` lists who loads what.

## Limits

- Lose no rule: the change description lists each rule taken out of the skill, with where it stands now, or why it is deleted.
- Change no behaviour of `lym board`; only texts and `--help` change.
- State each rule in one place, and write no list of wrong examples.
- Set no target for the length. Judge each sentence by whether a session would act differently without it.
