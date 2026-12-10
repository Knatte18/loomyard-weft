# Move the orch role's rare-event sections to on-demand files

Every orch session loads `contracts/orchrole/orch-role.md` whole at each start,
though much of it serves events an orch meets rarely, and parts of it repeat the `ly:board` and `board-policy` skills.
This change keeps in the main file what an orch acts on in most sessions,
moves what only a rarer event needs into on-demand `role-*.md` files the main file lists by their event,
and cuts passages that repeat a skill the orch loads or another passage of the role.
The main file goes from 444 lines and 30,852 bytes to 357 lines and 24,277 bytes, its leading comment included.

## Which sections orchs use

A new study, `docs/research/tokens/orch-role-section-use-2026-12-10/report.md`, with its script beside it,
counts per section the calls and mail six orch sessions of 2026-12-03 to 2026-12-10 acted on.
The run loop, the notices, Investigating a stop, the why on every call, holding a run, Reaching Slack, After landing,
the board's decision recording and Messaging's posts and replies appear in most sessions.
No session acted on a run's pull request, a raddle split's approval or a decision note;
one acted on Remote Control, one on a bench's `lym fabric add`, two on an IDE,
and one `lym loom decision add` call of 155 was refused.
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
The side-file list gains a line for each new file,
and the `role-run-calls.md` and `role-beams.md` lines name their added events.

## Rules cut

| Rule | Why |
|---|---|
| A new task is `draft` until released | `ly:board` says it |
| Released tasks start in queue order, and `lym board queue` moves one only on the operator's word | `ly:board` says both |
| The list of inner-run recipes, and what a motif run, a Sketch and its raddle run are | `ly:board` and `board-policy` say it |
| The run loop's pointer for moving a running task to another parent | The side-file list names that event for `role-beams.md` |
| Read an entry's project from its `project` field | `ly:board` says it |
| Never set or lift `parked` without the operator's word | `ly:board` says only the operator, or an orch on the operator's word, sets or lifts it |
| Write an operator decision on an entry no run holds into its body | `board-policy` says it |
| Once a held task's scope is closed, a call is a ruling and late work a note | `role-run-calls.md` says it, and the main file now points there for decisions on a held task |
| `beam.land_notice` is on for every task through the prime's `beam.yaml`, and a task may turn it off | `ly:board` says it |
| Dobby starts each task that became ready | The run loop's first item says it |
| This repository's orch-only rules go in the orch rules | `role-findings.md` says it, read before the orch rules change |

No rule on the operator's go-ahead, a release, the autonomy module's mail or a knock-off was cut or moved.
The Messaging section's account of how mail arrives is reworded into fewer lines with the same content.

## Tests

The role's tests read the on-demand files from `orchrole.OnDemand`, which now holds the five new files,
and require each to be listed once in the main file, which it is.
No test or doc named a moved section.

## Merge danger

**Door:** two-way
**Blast radius:** orch
