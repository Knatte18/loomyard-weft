# Stop outsider issues at intake, before the board

`intake-outsider-before-board` · Task · enhancement, board, dobby · running · Code-Burler-Review

## Seen

Intake imports an issue an outsider wrote to as a normal note marked `outsider_text`.
Triage, the sweep and tidy then skip that note, so it sits on the board with no run and no line telling anyone why.
On 2026-12-15 issues #462, #463 and #464 landed this way: written by a second account of the operator's,
not the hub's own token, and the orch found them only when the operator asked why triage had not started.

## Idea

Stop an outsider's issue at intake, before it reaches the board.
The intake agent leaves such an issue open on GitHub, imports nothing from it, and reports it in its report and its `[dobby intake]` line as waiting for the operator's vetting.
Only after the operator vets it does it come onto the board, as an ordinary note that triage covers.
The board then holds no entry that triage silently skips for outsider text.
