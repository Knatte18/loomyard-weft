# Move the orch role's rare-event sections to on-demand files

Every orch session loads `contracts/orchrole/orch-role.md` whole at each start,
though much of it serves events an orch meets rarely, and parts of it repeat the `ly:board` and `board-policy` skills.
This change keeps in the main file what an orch acts on in most sessions,
moves what only a rarer event needs into on-demand `role-*.md` files the main file lists by their event,
and cuts passages that repeat a skill the orch loads or another passage of the role.
The main file goes from 444 lines and 30,852 bytes to 362 lines and 24,605 bytes, its leading comment included.

## Which sections orchs use

A new study, `docs/research/tokens/orch-role-section-use-2026-12-10/report.md`, with its script `count_sections.py` beside it,
counts per section the calls and mail six orch sessions of 2026-12-03 to 2026-12-10 acted on.
The run loop, the notices, Investigating a stop, the why on every call, holding a run, Reaching Slack, After landing,
the board's decision recording and Messaging's posts and replies appear in most sessions.
No session acted on a run's pull request, a raddle split's approval or a decision note;
one acted on Remote Control, one on a bench's `lym fabric add`, two on an IDE,
and one `lym loom decision add` call of 155 was refused.
The After landing mail count takes every mail whose first line names a landing, so it overlaps the notice rows.
The study is indexed in `docs/research/README.md` and marked acted on by this change.

## Rules moved

| Rule | From | To |
|---|---|---|
| A run waiting at PR-Review, ending its review, never approving, merging or commenting on its pull request | A run's pull request | new `role-pull-request.md` |
| The operator's and the orch's approval of a raddle split, and how to answer one | A raddle split's approval | new `role-raddle-split.md` |
| What a stop's fork reads and reports, the re-check before acting on it, one fork per slug, open forks named in the orch note | Investigating a stop | new `role-stop-forks.md` |
| No bench or exploration as the orch's own background agent; a bench's worktree from `lym fabric add`; no `--adopt-local` | The board, Working rules | new `role-benches.md` |
| A Codex run's effort cap and a Codex reviewer's context | Working rules | new `role-benches.md` |
| `lym orch rc-on` for Remote Control, never injecting `/remote-control` | Messaging | new `role-operator-tools.md` |
| An IDE opens only on the operator's ask | Working rules | new `role-operator-tools.md` |
| Several decisions in one `--from` call; `--amends-plan` once the plan is approved; the PATTERN flags | The board | `role-run-calls.md`, Recording an operator decision on a held task |
| When the decision verb refuses for want of a record, during Discussion-Write and before Record-Write commits, and what to do for each | The board | `role-run-calls.md`, same section |
| Recording a change of a beam project's scope, and what the project record holds | The board | `role-beams.md`, A beam project's scope |

The main file keeps the decision-note title rule, since its `decision_note_title` marker renders only there,
and keeps the rule that an orch's agent only reads and answers within its turn's scope, as one line pointing to `role-benches.md`.
It also keeps the lines on a project's release, on the operator's park and its lift,
and on reading `role-findings.md` before changing the orch rules.
The side-file list gains a line for each new file,
and the `role-run-calls.md` and `role-beams.md` lines name their added events.
The `role-stop-forks.md` line also names writing or resuming from an orch note that names an open fork,
so a resumed session reads the fork rules before it acts on a fork still open.

## Rules cut

| Rule | Why |
|---|---|
| The list of inner-run recipes, and what a motif run, a Sketch and its raddle run are | The list only described the recipes: `ly:board` states motif, the Sketch and raddle, and `board-policy` states arras; sampler and hardener are named in no file the orch loads at start |
| The run loop's pointer for moving a running task to another parent | The side-file list names that event for `role-beams.md` |
| Read an entry's project from its `project` field | `ly:board` says it |
| Write an operator decision on an entry no run holds into its body | `board-policy` says it |
| Once a held task's scope is closed, a call is a ruling and late work a note | `role-run-calls.md` says it, and the main file now points there for decisions on a held task |
| `beam.land_notice` is on for every task through the prime's `beam.yaml`, and a task may turn it off | `ly:board` says it |
| The After landing bullets' "sent whatever `beam.land_notice` reads", on the motif Sketch line and the empty landing line | The section's opening lines already say both lines are sent whatever it reads |
| Dobby starts each task that became ready | The run loop's first item says it |
| The JSON form of the Sketch promote call, `lym board promote '{"slug":"<slug>","depends_on":[...]}'`; the line now names `lym board promote` and its `depends_on` field | `ly:board` gives the call's form for a Sketch with `depends_on` |

No rule on the operator's go-ahead, a release, the autonomy module's mail or a knock-off was cut or moved.
The Messaging section's account of how mail arrives is reworded into fewer lines with the same content,
and the darn run's Code-Review lines and the board section's opening lines are joined with no change of content.

## Tests

`internal/orchengine/prompt_test.go` and `contracts/stencils/registry_test.go` read the on-demand files from `orchrole.OnDemand`,
which now holds the five new files.
The prompt test requires the main file to list each on-demand file once, which it does.
No test or doc named a moved section.

## To check by hand

- Run the tests of `contracts/orchrole`, `contracts/stencils` and `internal/orchengine`.
- Start an orch session and confirm each new file renders beside the role and its side-file line reads as an event to act on.

## Merge danger

**Door:** two-way
**Blast radius:** orch
