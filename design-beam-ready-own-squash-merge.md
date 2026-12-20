# lym beam ready asks for a merge-in after the beam's own pull request is squash-merged

`beam-ready-own-squash-merge` · Task · bug, landing · draft

Depends on: [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`landing-batch-ke-followup-377eee`](design-landing-batch-ke-followup-377eee.md)

Imported from [issue #528](https://github.com/Knatte18/loomyard/issues/528).

## Seen

A beam's branch was brought up to date with its parent, `main`, by `lym beam merge-parent`, before its pull request was opened.
The pull request was then squash-merged on GitHub, which is the repository's merge method.
`lym beam ready <beam>` refused afterwards with "the parent branch holds commits the beam lacks",
naming `lym beam merge-parent` as the way forward.

The only commit the beam lacked was the squash commit of its own pull request:
its tree equals the beam's head, and every other commit of `main` was already in the beam's history.
So a second merge-in task had to run, with an empty diff, only to let the beam close.

## Expected

Once the beam's recorded pull request is merged, `lym beam ready` accepts a parent whose only commits beyond the beam are that pull request's merge or squash commit,
or any commits whose combined tree equals the beam's head;
it never asks for a merge-in that changes nothing.
The same holds for the landing that follows: a beam whose work is already in its parent through its own pull request lands without another merge.

## Issue comment, 2026-12-20

The same holds for `lym beam ready` itself: once the beam's recorded pull request is merged on GitHub, the beam's work is in its parent, so closing the beam (recording the landing, removing the pair, marking the project done) needs no separate ready step. lym should detect the merged pull request and finalize the beam on its own.

## Scope

This task fixes what "Seen" and "Expected" state.
The automatic finalize in the issue comment is a new capability and is not part of it.